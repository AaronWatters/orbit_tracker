# orbit_tracker
Javascript support for drag and scroll events to callback for "orbit" style control of images and canvases

`OrbitTracker` normalizes pointer drag and wheel input into simple callback payloads that are easy to map to pan/zoom behavior.

## Usage

```html
<script src="./orbit_tracker.js"></script>
<script>
  const tracker = new OrbitTracker(dom_object, (payload) => {
    console.log(payload);
  });
</script>
```

- Constructor form: `new OrbitTracker(dom_object, callback)`
- `callback` receives:
  - Drag updates: `{ action: "move", dx, dy, width, height }`
  - Drag release: `{ action: "move to", dx, dy, width, height }`
  - Wheel input: `{ action: "scroll", delta, deltaMode, width, height }`

`dx` and `dy` are normalized by the tracked element size, so values represent viewport-relative movement.  
Call `tracker.destroy()` when you no longer need tracking.

## Demo

Open [tracker_demo.html](./tracker_demo.html) in a browser to try drag-to-pan and wheel-to-zoom on an SVG surface.
