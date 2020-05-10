operator | name | allowable types | description
---|:---:|:---:|---|
`a+b` | plus | `a: any` `b: any` | *adds `a` and `b` in pitch space*
`+a` | unary plus | `a: any` | *converts `a` to a `number`. shorthand for `number()`*
`a-b` | minus | `a: any` `b: any` | *subtracts `a` from `b` in pitch space*
`-a` | unary minus | `a: any [except freq]` | *negates or inverts the direction of `a`. shorthand for `inverse()`*
`a*b` | multiply | `a: any` `b: number` | *scales `a` by `b` in pitch space*
`a/b` | divide | `a: any` `b: any` | *if `b` is a `number`, divides `a` by `b` in pitch space. if both are `intervals`, returns the `number` that `b` must be multiplied by to get `a`*
`a%b` | modulo | `a: any` `b: any` | *returns the remainder when `a` is divided by `b` in pitch space. for example, an interval `x` can be brought into the range of an octave by taking `x % 2:1`*
`a^b` | power | `a: number` `b: number` | *takes `a` to the `b` power*
*`expression;`* | semicolon | `expression: any` | *the end of a statement; nullifies the return value of `expression`*
`a#b` | hash | `a: any` `b: number` | *an `et` representing `a` steps in `b`-ET. if `a` is not a `number`, it is converted to an `et` with base `b`. shorthand for `et(a, b)`*
`#a` | unary hash | `a: any` | *converts `a` to an `et` with base 12. shorthand for `et(a)`*
`a:b` | colon | `a: number` `b: number` | *returns the `ratio` of `a` to `b`. shorthand for `ratio(a, b)`*
`:a` | unary colon | `a: any [except freq]` | *converts `a` to a nearby integer `ratio`. shorthand for `ratio(a)`*
`a:b:c:d ...` | compound ratio | `number` | *`:` is overloaded to allow for many `ratios` to be generated at once. for example, `4:5:6:7` returns a `list`: `'(5:4, 6:4, 7:4)`*
`a hz` | hertz | `a: any [except ratio]` | *converts `a` to a `freq`. shorthand for `freq(a)`*
`a c` | cents | `a: any` | *converts `a` to a value in `cents`. shorthand for `cents(a)`*