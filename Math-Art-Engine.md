# Funebra Math-Art Engine

The engine generates **visual structures from equations**.
It uses bn-points, polygon constructs, curve formulas,
and custom Funebra-helpers.

---

### Engine Capabilities
- Torus + torus-knots + banana-knots
- PolyBezier dynamic curve growth
- LED-pixel matrix export
- WebM/GIF/PNG rendering

Example module:

```js
Funebra.polybezier(points, tension);
Funebra.torus(segments, inner, outer);
Funebra.export.webm(60fps);
