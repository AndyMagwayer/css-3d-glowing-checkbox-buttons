# css-3d-glowing-checkbox-buttons

## Keep the switch selector structure intact

[main.css](main.css) uses `input:checked ~ span` and `input:checked ~ i`. When adapting [index.html](index.html), keep those elements after the checkbox under the same parent; wrapping the icon in a new element breaks the sibling selector even though clicking the checkbox still changes its native state.
