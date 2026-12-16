# OrbitTracker implementation brief for GitHub Copilot

Build two files in the same directory.

- `orbit_tracker.js` contains the vanilla JavaScript class `OrbitTracker`.
- `tracker_demo.html` is a self-contained demo that loads that script and uses its events to pan and zoom an inline SVG.

Use native browser APIs and a classic script that exposes `window.OrbitTracker`. The demo should work when opened directly from disk. Keep all tracker logic in the JS file and all demo markup, styling, and rendering logic in the HTML file.

## Public API

Construct a tracker with `new OrbitTracker(dom_element)`. The supplied element is both the event target and the measurement surface. It can be an HTML element such as an image, canvas, or wrapper, or an inline `<svg>` element. Wrap replaceable content when the interaction surface needs to stay mounted across updates.

The constructor attaches listeners. Set `tracker.callback` to a function that accepts one event object. The callback defaults to `null`. Each emission calls the current callback once if one is assigned, with a fresh plain object. Add `tracker.destroy()` to remove all installed listeners and end any active drag. Calling it again has no effect.

## Callback contract

| Action | Object passed to the callback |
| --- | --- |
| Drag update | `{ "action": "move", "dx": dx, "dy": dy, "width": width, "height": height }` |
| Drag release | `{ "action": "move to", "dx": dx, "dy": dy, "width": width, "height": height }` |
| Wheel input | `{ "action": "scroll", "delta": delta, "deltaMode": deltaMode, "width": width, "height": height }` |

- Measure `width` and `height` from the element's `getBoundingClientRect()` in CSS pixels. Use the same rectangle from pointer down for all events in that drag. Measure again for each wheel event. Skip starting a drag or reporting a wheel event when either dimension is zero.
- For a drag, subtract the initial `clientX` and `clientY` from the current coordinates, then divide the horizontal displacement by `width` and the vertical displacement by `height`. Right and down are positive. Keep fractional values and allow offsets outside the element, including magnitudes greater than one. Use the element rectangle even when an image is letterboxed or a canvas has a different backing resolution.
- For a wheel event, forward `event.deltaY` as `delta` and `event.deltaMode` as `deltaMode`. The mode identifies whether the browser reported pixels (0), lines (1), or pages (2). Preserve the sign and fractional values. The caller decides how to use them.
- For example, a drag on a 500 × 300 CSS-pixel element that goes 50 pixels right and 60 pixels up emits `{ "action": "move", "dx": 0.1, "dy": -0.2, "width": 500, "height": 300 }`.

## DOM event handling

| Event | Required behavior |
| --- | --- |
| `pointerdown` | Accept the primary button or touch contact when no drag is active. Record its pointer ID, start coordinates, and surface dimensions. Capture the pointer on the supplied element. |
| `pointermove` | For the active pointer, emit `"move"` with the cumulative offset from the press. |
| `pointerup` | For the active pointer, compute the offset from the release coordinates, clear drag state, and emit exactly one `"move to"`. Send this even if no move was received. |
| `pointercancel` | Clear state for the active pointer without emitting a release. |
| `lostpointercapture` | Clear state only if the event belongs to a drag that is still active. Capture loss after a normal release has no effect. |
| `wheel` | Emit `"scroll"` independently of drag state. Use a non-passive listener and prevent the default page scroll for wheel input handled by the tracker. |

Pointer capture keeps the drag active outside the surface. Ignore move and release events from other pointers. On destruction, release capture for the active pointer if the element still holds it, and clear its state without emitting. For image surfaces, set `draggable="false"` in the calling markup to suppress native image dragging. For a surface that should handle touch drags, set `touch-action: none` on it in the calling page.

The tracker reports input facts. Pan, rotation, zoom, remote transport, and image replacement belong in the callback consumer.

## SVG demo

- Show a fixed SVG viewport with a visible border, a grid, and a few recognizable shapes inside an SVG group. Give the viewport a `viewBox` and size it proportionally with CSS. Attach the tracker to the outer SVG and transform the inner artwork.
- Use the callback to simulate a remote consumer locally. On `"move"`, preview the pan by adding the cumulative displacement to the pan at the start of the gesture. On `"move to"`, commit the offset from the release coordinates. For this proportional viewport, multiply `dx` and `dy` by the viewBox width and height to get the SVG-unit offsets. Successive drags should continue from the last committed pan.
- Keep canceled previews local to the demo. Listen for `pointercancel` and `lostpointercapture` on the SVG and clear any pending pan preview. Clear the preview on `"move to"` before capture ends so the subsequent capture loss leaves the committed pan visible.
- On `"scroll"`, convert the wheel delta according to its mode and map it to a bounded SVG scale around the viewport center. Keep scale and pan as independent state so scrolling during a drag does not reset either. Apply this mapping in the demo callback.
- Include brief instructions for dragging and scrolling, a display of the last emitted event object, and enough space around the SVG to try releasing outside it. Apply `touch-action: none` to the SVG.

## Manual checks

1. Open the demo directly in a browser. Drag the SVG artwork, move outside the bordered viewport, and release. The final pan should match the release position and the display should show a single `"move to"`.
2. Drag again and check that the artwork starts from its committed position. Resize the viewport between drags and confirm that moving by the same fraction of the viewport produces the same normalized offset.
3. Scroll over the SVG. The artwork should scale, the page should stay in place, and the payload should show the original wheel delta, its unit, and the displayed dimensions.
4. For touch input, verify that the SVG accepts a one-finger drag. If the browser cancels the pointer or capture is interrupted before release, confirm that the preview clears and the next drag works.
5. In a local check on an image or HTML canvas, attach the same class and verify the same payload shapes. After calling `destroy()`, verify that the tracker produces no further callbacks.
