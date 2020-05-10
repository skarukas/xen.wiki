## construction / conversion functions
function | input type(s) | return type(s) | description
---|:---:|:---:|---|
`ratio(a)` | `a: any [except freq]`| `ratio`| *converts `a` to a nearby integer `ratio`. if `a` is a `number`, returns `a:1`*
`ratio(a, b)` | `a: number`, `b: number` | `ratio`| *constructs the `ratio` `a:b`. `a` and `b` must be positive.*
`et(a)` | `a: any` | `et`| *converts `a` to an `et` with a base of 12*
`et(a, b)` | `a: any`, `b: number` | `et`| *converts `a` to an `et` with a base of `b`. if `a` is a `number`, constructs the `et` `a#b`*
`freq(a)` | `a: any [except ratio]`| `freq`| *converts `a` to a `freq`, treating `et` and `cents` as `notes` (absolute pitches)*
`cents(a)` | `a: any` | `cents`| *converts `a` into `cents`*
`number(a)` | `a: any`| `number`| *extracts a numeric value from `a`.* <ul><li>*`et`: its size in 12ET steps*</li><li>*`cents`: the number of cents*</li><li>*`freq`: the number of hertz*</li><li>*`ratio`: the numerator divided by the denominator*</li></ul>
`list(a, b, ...)` | `any` | `list` | *construct a `list` from the given arguments*
`'(a, b, ...)` | `any`|`list` | *construct a `list` from the given arguments*
`mtof(a)` | `a: number\|cents\|et`| `freq`| *just like `freq()`, but can only take in certain types*
`ftom(a, b?)` | `a: number\|freq`, `b: number`| `et` | *just like `et()`, but can only take in certain types*

## mathematical functions
function | input type(s) | return type(s) | description
---|:---:|:---:|---|
`inverse()` | | |
`random()` | | |
`random(a)` | | |
`round()` | | |
`floor()` | | |
`ceil()` | | |
`abs()` | | |

xen also includes the functions `max`, `min`, `sin`, `cos`, `tan`, `asin`, `acos`, `atan`, `log`, `exp`, and `sqrt`, which only operate on `numbers`.

## playback and analysis functions
function | input type(s) | return type(s) | description
---|:---:|:---:|---|
`play()` | | |
`approxpartials()` | | |
`simplify()` | | |
`just()` | | |
`closest()` | | |
`closest()` | | |

## Lists

### List Mapping
For many functions/operators, if a `list` is given as the first argument, that function will map to each element in the `list`:
- `fn('(a, b, c))` will evaluate to `'( fn(a), fn(b), fn(c) )`.
- For example, `freq('(#69, 440, 6900c))` yields `'(440hz, 440hz, 440hz)`.

### Elementwise List Operations
Some functions/operators can take multiple `lists` of the same size as input and apply the function across the `lists`:
- `fn('(a1, a2, a3), '(b1, b2, b3))` will evaluate to `'( fn(a1,b1), fn(a2,b2), fn(a3,b3) )`.
- For example, `ratio('(1, 2, 3), '(4, 5, 6))` yields `'(1:4, 2:5, 3:6)`.