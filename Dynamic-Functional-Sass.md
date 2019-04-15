> This is a beta feature, to use this, add `@import "edje/hh"` at the bottom of settings file 

You can use any value, not limited to what you already defined. Example:

```sass
.example
  +hh( p1_2  mb-1  b1px/solid/--main  h73p  bgc--main_10 )
```

  Result:

```css
.example {
  padding: 1.2rem;
  margin-bottom: -1rem;
  border: 1px solid var(--main);
  height: 73%;
  background-color: rgba(var(--main-rgb, 0.10);
}
```

## Important Variables

In **edje/hh.scss** you will find these variables:

1. `$h-prop-shorthand` - Contains the shorthand syntax of CSS Property. For example "bgc" becomes "background-color".

1. `$h-value-shorthand` - Contains the shorthand syntax of CSS Value. For example "x" becomes "repeat-x" so you only need to write **"bgr-x"** to repeat the background in X-axis.

1. `$h-root-colors` - Each item will be turned into two CSS Variables. The second one will have `-rgb` prefix like `--black-rgb` and get assigned comma-separated RGB value like `0, 0, 0`.  
  
    The RGB variable is used when we specify color opacity like `bgc--black_10` which is translated to `background-color: rgba( var(--black-rgb), 0.10 )`

## Rules


|                          Rule                          |    Example    |                 Result                  |
|--------------------------------------------------------|---------------|-----------------------------------------|
| **Number Value**                                       |               |                                         |
| If unit not specified, use "rem"                       | `p1`          | `padding: 1rem`                         |
| Underscore becomes decimal dot.                        | `mb1_5`       | `margin-bottom: 1.5rem`                 |
| Letter "p" in last char becomes percent                | `h100p`       | `height: 100%`                          |
| Don't separate with dash except negative               | `mb-200px`    | `margin-bottom: -200px`                 |
| **String Value**                                       |               |                                         |
| Separate with dash                                     | `maxw-none`   | `max-width: none`                       |
| Slash becomes empty space                              | `m0/auto`     | `margin: 0 auto`                        |
| **CSS Variable**                                       |               |                                         |
| Double dash becomes CSS Variable                       | `bgc--main`   | `background-color: var(--main)`         |
| If followed by underscore, it becomes `rgba()` opacity | `c--black_75` | `color: rgba( var(--black-rgb), 0.75 )` |