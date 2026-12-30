# css-3d-glowing-checkbox-buttons

Source: [index.html](index.html).

## Trace the icon halo independently of the button surface

The checked icon in [main.css](main.css) uses four consecutive `drop-shadow()` filters at 5, 8, 12 and 16px. The label surface instead uses `box-shadow` on its sibling span. Temporarily disable the icon's filter while leaving the span styles enabled: the button can still look pressed without the halo around the actual glyph. Retune icon intensity independently from the label's depth.
