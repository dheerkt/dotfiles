---
name: webgpu-web-design
description: Design and build browser-based WebGPU sites, shader-driven hero sections, and interactive graphics with JavaScript and WGSL. Use for canvas and HTML integration, multi-pass rendering, procedural illustration, CSS mask reveals, reduced-motion and no-WebGPU fallbacks, performance tuning, or studying the Psychoscript landing page. Includes visual techniques that also apply to Psychopomp; use the psychopomp skill for native rendering or video authoring.
---

# WebGPU Web Design

1. **Choose one interaction worth rendering.** Define what the visitor sees, does, and gets back. Prototype the composition with HTML, CSS, and still art first. Choose WebGPU when a live simulation, procedural scene, or responsive material adds something a static image or video cannot.
2. **Make the page usable before the GPU starts.** Keep copy, navigation, and controls in semantic HTML. Show composed still art on first paint. If WebGPU is missing, adapter or device creation fails, shader setup fails, or the device is lost, preserve that experience. Check `prefers-reduced-motion` before starting animation and respond when it changes.
3. **Separate the page, show, and renderer.** Let the DOM own focus, controls, and page state. Let the renderer own GPU resources and frame drawing. Keep the show timeline or interaction state outside the shaders. Treat purely decorative canvases as hidden from assistive technology; provide equivalent controls and content for meaningful canvas interactions.
4. **Start with the smallest pass graph.** Draw one frame, then introduce separate passes where profiling shows a benefit or the effect needs intermediate textures. Start with a capped render pixel count; test before tuning adaptive resolution. Pause continuous drawing when the view is hidden. Load expensive audio and later effects when needed; unlock audio from a user gesture.
5. **Check the browser experience.** Test desktop and mobile, keyboard navigation and visible focus, reduced motion, no WebGPU, resize, and console errors. For full-screen effects, test a lower-powered target; measure frame time and startup separately. Make sure the page can be read and navigated while the renderer is absent.

## References

- [Psychoscript source guide](references/renderer-patterns.md): where to find the front switch, radial reveal, fluid passes, frame budget, and audio worklet in the archived source.
- [Look development](references/look-development.md): composition, print texture, lettering, and how to adapt the same visual ideas to Psychopomp.

The raw originals under `references/source/` are for study. Search for the relevant symbol and read nearby lines; `liquid.js` alone is about 14,000 lines. The snapshot omits artwork and audio assets; use the upstream repository if you need the complete runnable site.
