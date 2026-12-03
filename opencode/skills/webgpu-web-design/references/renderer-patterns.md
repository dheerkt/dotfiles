# Psychoscript Source Guide

The five files in [`source/`](source/) are unchanged snapshots of the public [Psychoscript site](https://psychoscript.com/). They match [`website/site/` at upstream commit `fa82fd6`](https://github.com/anomalyco/psychoscript/tree/fa82fd6262c373211bfea1aebe72e9974659769e/website/site). The upstream [MIT license](source/LICENSE) is included. Artwork, audio, and data files referenced by these sources are not bundled.

| File | Search for | What to study |
|---|---|---|
| [`index.html`](source/index.html) | `dataset.front`, `<noscript>` | HTML-first page, front selection before paint, and still fallback |
| [`styles.css`](source/styles.css) | `@property --hole`, `html.drawn .corp`, `art/paper.svg` | CSS radial mask variant, live-renderer handoff, and grain |
| [`liquid.js`](source/liquid.js) | `createLiquid`, `encodeStep`, `requestAdapter`, `maxPixels`, `device.lost` | GPU setup, fluid passes, compositing, and adaptive resolution |
| [`sound.js`](source/sound.js) | `createSound`, `audioWorklet.addModule`, `unlock` | Audio context activation, sample playback, and worklet wiring |
| [`voice.worklet.js`](source/voice.worklet.js) | `SAYINGS`, `mouthAt`, `registerProcessor` | Formant synthesis and speech timing |

## Page layers and reveal

The inline script chooses the front with `data-front` and sets `data-trip`. The stylesheet registers the animatable `--hole` length and uses `--trip-x` and `--trip-y` as the center of a radial mask. The CSS mask clears a foreground layer to expose the art behind it. Read the `html.drawn` overrides as well: once the live lens owns the effect, CSS removes the full-page mask. Do not treat the CSS snippet alone as the full production reveal.

For a smaller site, place still art behind the same mask. Anchor the reveal to the activated element, offer an immediate reduced-motion path, and update focus and click targets as layers change. A mask changes pixels; it does not remove covered links from the tab order.

## Fluid and composition

Read `simShader`, `run`, and `encodeStep` together. The simulation uses **fragment render passes**, with alternating textures for velocity, pressure, and dye. `run` starts a render pass and draws a fullscreen triangle. `encodeStep` moves velocity, measures divergence, iterates the pressure solve, updates velocity, and advects dye. There is no compute dispatch in that loop.

Read `createLiquid` and `draw` for the picture passes. The terminal, walkers, clouds, and sun can be drawn to bounded offscreen textures and sampled by the main picture; poses and bounds are prepared in JavaScript before the draw. The renderer warms the fluid in batches and limits canvas cost with a 6.2-million-pixel ceiling and adaptive resolution. Treat its settings as examples, then measure on your own targets.

## Audio

`sound.js` loads the worklet and handles AudioContext activation from a gesture. `voice.worklet.js` synthesizes voices and exports timing helpers; `liquid.js` also loads baked mouth and brow timing for the recorded tour through `loadTour`. Keep setup out of the first-frame path unless the experience depends on it, and offer a visible mute control.
