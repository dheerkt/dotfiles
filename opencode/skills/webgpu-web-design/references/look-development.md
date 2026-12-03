# Look Development

Psychoscript’s reveal works because it changes what the page *is*: dry enterprise copy gives way to a psychedelic print. The paper tab makes the transition feel caused by the visitor. Borrow the relationship between setup and payoff before borrowing the palette or renderer.

## Build the still first

- Establish one focal point and a readable silhouette before adding motion. Check a narrow crop early; a desktop illustration rarely scales directly to phone width.
- Design with ink, paper, and a limited set of accent colors. Psychoscript pairs warm ink (`#1d1614`) with cream (`#f6e3bd`) and saturated illustration colors. Use the brighter colors where attention belongs, rather than distributing them evenly.
- Use flat shading bands, ink edges, and a light paper grain to suggest print. Keep the grain behind reading text or dilute it enough to preserve contrast. Use hard offset shadows when the object should feel like a sticker or an ink layer.
- Treat expressive lettering as artwork while providing a semantic heading. Set ordinary copy in readable HTML and group related content through type scale and spacing.

## Give motion a cause

Reveal from the object the visitor touched, and use asymmetry in timing to give the movement weight. Hold the resulting composition long enough to read it. For a portfolio, try a recognizable still and one intentional reveal before committing to a full-screen simulation.

## Adapt to Psychopomp

Load the `psychopomp` skill for scene authoring and export. If it is not available in your session, read `.agents/skills/psychopomp/SKILL.md` in the Psychopomp repo. Transfer palette, type hierarchy, layers, and timing as design decisions. Start from an editorial or kinetic-poster kit, use stage elements for the illustration, and use an iris transition (`ReelSegmentPlan::irised`) for the equivalent of a radial browser reveal.

Use an artwork layer for paper texture; `StagePost::grain` adds render grain. Make hard shadows with an offset shape or copy of the artwork. For a procedural layer with poster bands, use `StageElement::shader` with `ShaderParam` inputs. That shader paints its own layer; it does not post-process the whole Stage. Inspect rendered stills before committing to any engine-wide effect. Keep the browser’s DOM state, CSS mask, and pointer-driven feedback out of the native scene.
