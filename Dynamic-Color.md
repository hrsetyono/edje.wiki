Available properties are:

- background-color (`bg`)
- border-color (`bc`)
- color (`c`)

Available values are listed in `$h-colors` and each will be outputted as 2 CSS Variables, one for storing Hex and the other one for RGB value.

Examples:

- `bg-black` becomes `background-color: var(--black);`
- You can add opacity at the end. `bg-black_10` becomes `background-color: rgba(var(--blackRGB), .10)`