## Available Properties

| Shorthand |     Property     |
|-----------|------------------|
| c         | color            |
| bg        | background-color |
| bc        | border-color     |

## Available Values

You need to define the available colors in `$h-colors` inside `_settings.scss`. By default it has some basic colors.

Each item of that list will be outputted into 2 CSS Variables. One for storing Hex color and the other for RGB color.

For example, we have this item in the list `white: #ffffff`. Edje will output:

```sass
:root {
  --white: #ffffff;
  --whiteRGB: 255, 255, 255

  ... // the other colors
}
```

## Rules

|                            Rule                             |  Example   |                   Result                   |
|-------------------------------------------------------------|------------|--------------------------------------------|
| Use the name from `$h-colors`                               | `bg-white`   | `background-color: var(--white)`             |
| You can add opacity value (1-99) with underscore            | `bg-main_10` | `background-color:rgba(var(--mainRGB),0.10)` |
| If the name isn't found in `$h-colors`, it will print as is | `c-inherit`  | `color: inherit`                             |

