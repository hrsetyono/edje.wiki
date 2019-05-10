## Available Properties

|     Shorthand      |                                   Property                                   |
|--------------------|------------------------------------------------------------------------------|
| m                  | margin                                                                       |
| mt, mr, mb, ml     | margin-top, margin-right, margin-bottom, margin-left                         |
| mv                 | margin-top + margin-bottom                                                   |
| mh                 | margin-right + margin-left                                                   |
| p                  | padding                                                                      |
| pt, pr, pb, pl     | padding-top, padding-right, padding-bottom, padding-left                     |
| pv                 | padding-top + padding-bottom                                                 |
| ph                 | padding-right + padding-left                                                 |
| ---                | ---                                                                          |
| bw                 | border-width                                                                 |
| btw, brw, bbw, blw | border-top-width, border-right-width, border-bottom-width, border-left-width |
| ---                | ---                                                                          |
| h                  | height                                                                       |
| minh               | min-height                                                                   |
| maxh               | max-height                                                                   |
| w                  | width                                                                        |
| minw               | min-width                                                                    |
| maxw               | max-width                                                                    |
| ---                | ---                                                                          |
| top                | top                                                                          |
| right              | right                                                                        |
| bottom             | bottom                                                                       |
| left               | left                                                                         |


## Rules

|              Rule               |  Bit       |         Result          |
|---------------------------------|------------|-------------------------|
| You can use any unit            | `h50vh`    | `height: 50vh`          |
| Default unit is "rem"           | `p1`       | `padding: 1rem`         |
| For percent unit, use "p"       | `h100p`    | `height: 100%`          |
| Underscore becomes decimal dot  | `mh1_5`    | `margin-right: 1.5rem; margin-left: 1.5rem` |
| It also supports negative value | `mb-200px` | `margin-bottom: -200px` |
