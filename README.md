# css-3d-glowing-checkbox-buttons

Open [index.html](index.html) for the standalone CSS demo.

## Diagnose the pressed shadow separately from the glow

In [`main.css`](main.css), the checked `span` declares two shadow components without a separating comma (`...rgba(...) 0 2px...`). The browser can discard that entire declaration while still applying the checked background gradient and the icon's white glow. Inspect computed `box-shadow` on a checked switch before editing the glow; separate intended shadow layers with a comma when fixing the style.
