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

**TABLE OF CONTENTS**

1. [Important Variables](#important-variables)
1. [Rules](#rules)
1. Shorthand Properties
    1. [Layout](#layout-properties)
    1. [Display](#display-properties)
    1. [Spacing](#spacing-properties)
    1. [Sizing](#sizing-properties)
    1. [Typography](#typography-properties)
    1. [Theme](#theme-properties)
1. [Shorthand Values](#shorthand-values)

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

## Layout Properties

|     Shorthand     |          Property           |
|-------------------|-----------------------------|
| pos               | position                    |
| top               | top                         |
| right             | right                       |
| bottom            | bottom                      |
| left              | left                        |
| float             | float                       |
| clear             | clear                       |
| z                 | z-index                     |

## Display Properties

|     Shorthand     |          Property           |
|-------------------|-----------------------------|
| d                 | display                     |
| v                 | visibility                  |
| ov                | overflow                    |
| ovx               | overflow-x                  |
| ovy               | overflow-y                  |
| cursor            | cursor                      |
| pe                | pointer-events              |
| us                | user-select                 |
| app               | appearance                  |
| bf                | backface-visibility         |
| **FLEX PARENT**   |                             |
| fld               | flex-direction              |
| flw               | flex-wrap                   |
| flf               | flex-flow                   |
| ai                | align-items                 |
| ac                | align-content               |
| jc                | justify-content             |
| **FLEX CHILDREN** |                             |
| fl                | flex                        |
| flg               | flex-grow                   |
| fls               | flex-shrink                 |
| flb               | flex-basis                  |
| as                | align-self                  |
| js                | justify-self                |
| order             | order                       |

## Spacing Properties

|     Shorthand     |          Property           |
|-------------------|-----------------------------|
| b                 | border                      |
| bw                | border-width                |
| bc                | border-color                |
| bs                | border-style                |
| brad              | border-radius               |
| **MARGIN** | |
| m                 | margin                      |
| mt                | margin-top                  |
| mr                | margin-right                |
| mb                | margin-bottom               |
| ml                | margin-left                 |
| mv                | margin-top; margin-bottom   |
| mh                | margin-right; margin-left   |
| **PADDING** | |
| p                 | padding                     |
| pt                | padding-top                 |
| pr                | padding-right               |
| pb                | padding-bottom              |
| pl                | padding-left                |
| pv                | padding-top; padding-bottom |
| ph                | padding-right; padding-left |

## Sizing Properties

|     Shorthand     |          Property           |
|-------------------|-----------------------------|
| h                 | height                      |
| minh              | min-height                  |
| maxh              | max-height                  |
| w                 | width                       |
| minw              | min-width                   |
| maxw              | max-width                   |

## Typography Properties

| Shorthand |    Property     |
|-----------|-----------------|
| c         | color           |
| fs        | font-style      |
| fz        | font-size       |
| ff        | font-family     |
| fw        | font-weight     |
| tt        | text-transform  |
| ta        | text-align      |
| va        | vertical-align  |
| lh        | line-height     |
| td        | text-decoration |
| ls        | letter-spacing  |
| lst       | list-style-type |
| ws        | white-space     |

## Theme Properties

| Shorthand  |      Property       |
|------------|---------------------|
| bg         | background          |
| bgc        | background-color    |
| bgp        | background-position |
| bgr        | background-repeat   |
| bgi        | background-image    |
| bgs        | background-size     |
| o          | opacity             |
| shadow     | box-shadow          |
| tr         | transition          |
| transition | transition          |
| tf         | transform           |
| transform  | transform           |

-----

## Shorthand Values


|  Prop   |   Shorthand   |                        Value                        |
|---------|---------------|-----------------------------------------------------|
| jc / ai | start         | flex-start                                          |
| pos     | absolute-fill | position absolute; top 0; right 0; bottom 0; left 0 |
| jc / ai | end           | flex-end                                            |
| jc / ai | around        | space-around                                        |
| jc / ai | between       | space-between                                       |
| brad    | circle        | 50%                                                 |
| brad    | pill          | 9999px                                              |
| td      | strike        | line-through                                        |
| td      | u             | underline                                           |
| bgr     | no            | no-repeat                                           |
| bgr     | x             | repeat-x                                            |
| bgr     | y             | repeat-y                                            |
| bgp     | ct            | center top                                          |
| bgp     | cc            | center center                                       |
| bgp     | cb            | center bottom                                       |
| bgp     | lt            | left top                                            |
| bgp     | lc            | left center                                         |
| bgp     | lb            | left bottom                                         |
| bgp     | rt            | right top                                           |
| bgp     | rc            | right center                                        |
| bgp     | rb            | right bottom                                        |

