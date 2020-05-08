name | creation | description
---|:---:|---|
`number` | `x`, `+x`, or `number(x)` | *a scalar numeric value, either an integer or decimal*
`list` | `list(a, b, ...)` or `'(a, b, ...)` | *an array-like container for storing values of any type*
`ratio` | `ratio(a, b)` or `a:b` | *a frequency ratio*
`et` | `et(a, b)`, `a#b`, or `#a` | *an equal-tempered value, `a` steps in `b`-ET (`#a` creates a 12ET value)*
`cents` | `cents(x)` or `x c` | *a value measured in cents (1200c = 1 octave)*
`frequency` | `freq(x)` or `x hz` | *a frequency measured in Hertz*
`waveshape` |  | *a special enumerated type passed to `play()` to change its timbre*

**number** 

**list** 

xen datatypes can be informally classified as either intervals or notes, with some taking on the properties of both.

**ratio** *[interval]*

**et** *[interval / note]*

**cents** *[interval / note]*

**freq** *[note]*
- constructor: `Hz` or `freq(...)`

**waveshape**
- a set of symbols to pass as arguments to `play()`
- stored in the following variables: 
   - `sine`
   - `triangle` (`tri`)
   - `sawtooth` (`saw`)
   - `square` (`rect`)