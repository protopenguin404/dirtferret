# Fix: cursor-activate clicks wrong location (CDP-native activation)

Branch: `dev/cursor-activate-cdp` (cut from `main` @ 873e950)

## The bug

PROGRESS.md documented it: pressing Enter on a highlighted element navigates to
unrelated pages (YouTube video link → Granger Boxes / H&R Block). Root cause is
twofold, both in the old `Engine::cursor_activate`:

1. **Stale bounds.** It clicked the center of `cursor.cached_elements[i]` bounds,
   captured once at query time. Nothing invalidated the cache on scroll, and dynamic
   pages (YouTube lazy-load/reflow) shift layout constantly. The click landed where
   the element *used* to be.
2. **Coordinate-space mismatch.** Bounds came from CDP `DOM.getBoxModel` (CSS px,
   viewport-relative *at fetch time*) but were dispatched through CEF
   `SendMouseClickEvent`, which expects view coordinates *now*. Any scroll between
   fetch and click shifted every click by the scroll delta.

This was hypothesis 2 + 4 from the original PROGRESS.md writeup, compounding.

## The fix

Keep the entire interaction inside one coordinate system by doing the click through
CDP itself, with geometry re-fetched at activation time. This is Puppeteer's
battle-tested `ElementHandle.click()` recipe:

```
DOM.scrollIntoViewIfNeeded {nodeId}
  → DOM.getContentQuads {nodeId}          (fresh, viewport-relative CSS px)
      → first quad with visible area, center point
        (fallback: fresh DOM.getBoxModel if quads missing/degenerate)
  → Input.dispatchMouseEvent mouseMoved   (hover state for menus/JS mouseover)
  → Input.dispatchMouseEvent mousePressed  (left, clickCount 1)
  → Input.dispatchMouseEvent mouseReleased
```

Fetch and dispatch share the same space, microseconds apart — stale bounds and
coordinate mismatch both disappear. Node IDs (unlike bounds) stay valid until
`DOM.documentUpdated`, and the existing observer already dirties the element cache
on that event, so activating by cached `node_id` with fresh geometry is sound.

## What changed

- `core/engine/dom_bridge.{h,cc}` — new `activate_node(node_id, done)` implementing
  the chain above via the existing `send_cdp` callback style; new private
  `dispatch_click(x, y, done)` helper. Logs `[dom] activate node=N point=(x,y)` per
  attempt so you can watch coordinates on stderr.
- `core/engine/engine.{h,cc}` — `cursor_activate` is now async
  (`std::function<void(bool)>` callback, matching its cursor siblings), delegates to
  `activate_node`, and marks the element cache dirty on failure so the next cursor
  op re-queries instead of reusing a dead cache. The old center-math +
  `send_mouse_event` down/up pair is gone. Real mouse clicks from the TUI are
  untouched.
- `core/main.cc` — `cursorActivate` RPC awaits the CDP chain via the same
  promise-fulfiller pattern as `cursorNext`. No schema change.
- `tui/src/main.rs` — the `cursor-activate` action awaits the RPC like every other
  cursor action.

## How to verify (A/B against main)

Same steps on `main` and on this branch, in kitty/WezTerm/Ghostty:

```bash
nix develop; build-core; build-tui; run-tests   # 83 tests stay green
# run core + tui, then:
#   :goto news.ycombinator.com
#   scroll down 2-3 screens (j or wheel)
#   f → n/Tab to a specific story link → Enter
```

- **main:** navigates somewhere unrelated — the click lands scroll-delta off.
- **this branch:** lands on the highlighted link; core stderr shows
  `[dom] activate node=… point=(x,y)` with sane viewport coords.

Then the original repro: `:goto youtube.com`, let the homepage lazy-load ~10s,
`f` → pick a video link → Enter.

## Known follow-ups (out of scope here)

- `send_scroll_event` always scrolls at (0,0) — should use the tracked
  `last_mouse_x/y` so nested scroll areas get targeted correctly.
- `inject_cursor_visual` positions a `position:absolute` div using viewport coords
  (same coordinate-family wrinkle; cosmetic — `Overlay.highlightNode` is node-based
  and already correct).
- Async `createBuffer` returning the real browser ID (kills the TUI's startup sleep
  and `unwrap_or(1)` fallbacks).
- Visual-viewport clamping of quads via `Page.getLayoutMetrics` (Puppeteer does this
  for partially visible elements; `scrollIntoViewIfNeeded` makes it unnecessary for
  v1).
