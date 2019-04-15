 You can use any value, not limited to what you already defined. Example:

    +hh( p1_2 mb-1 b1px/solid/--main  h73p bgc--main_10 )

  Result:

    padding: 1.2rem;
    margin-bottom: -1rem;
    border: 1px solid var(--main);
    height: 73%;
    background-color: rgba(var(--main-rgb, 0.10);

  RULES:

  - The property is pre-defined in $h-prop-shorthand.

  - If the value is NUMBER, don't separate with dash, unless it's negative number. Example: "m1" is 1rem margin while "m-1" is -1rem margin.
  
  - If the value is STRING, separate with dash. Example: "m-auto".


  SPECIAL SYNTAX:

  - Underscore (_) becomes decimal dot (.)

  - Underscore (_) that is following a CSS Var becomes rgba() opacity. Example: "bgc--main_10"

  - Letter "p" as last character becomes percent (%).

  - Double dash (--) becomes CSS Variable / Custom Property. Because of its dynamic nature, we can't refer to Sass variable, so we need to create CSS Variable.

  - Slash (/) becomes empty space.