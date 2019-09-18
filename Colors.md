## CSS Variable

Go to setting and check out a variable called `$h-colors`. This is where the magic is kept

Each item in there will be printed as CSS Variable. So you can use them like this:

```sass
p
  background-color: var(--red)
  color: var(--yellow)
```

We provide 3 functions to make color darker, lighter, and transparent:

```
h-darken( $name, $percentage )
h-lighten( $name, $percentage )
h-rgba( $name, $alpha )
```

- **$name** (string) - Color name with double dash like `--red`.
- **$percentage** (number)
- **$alpha** (number) - between 0 to 1.

EXAMPLE

```sass
div
  background-color: h-rgba( --red, .2 )
  color: h-lighten( --black, 15% )

h1
  color: h-darken( --white, 20% )
```


## Short Syntax

Each item can be combined with these properties:

- Color (`c`)
- Background color (`bg`)
- Border color (`bc`)

EXAMPLE

```sass
div
  +h( bg-orange c-white )

// RESULT:
div
  background-color: var(--orange)
  color: var(--white)
```

You can add **transparency** by adding underscore and the percentage.

EXAMPLE

```sass
div
  +h( bg-orange_50 c-white_75 )

// RESULT:
div
  background-color: rgba(var(--orangeRGB), .50)
  color: rgba(var(--whiteRGB), .75)
```