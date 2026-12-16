# css-3d-glowing-checkbox-buttons

## Why the icons can disappear independently

[index.html](index.html) loads Font Awesome 6.4.0 separately from [main.css](main.css). If the switch silhouettes and checked glow remain but phone, plane or Wi-Fi symbols are absent, inspect the Font Awesome stylesheet and font requests; the symbols are not drawn by the checkbox rules.
