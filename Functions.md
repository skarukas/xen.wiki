Built-in xen functions are designed to be flexible, and they are generally overloaded to take in varying numbers of arguments in varying orders. Many of them also automatically map across `lists` (see [Lists](#Lists)).

## construction / conversion functions
function | input type(s) | return type(s) | description
---|:---:|:---:|---|
`ratio(a)` | `a: any [except freq]`| `ratio`| *converts `a` to a nearby integer `ratio`. if `a` is a `number`, returns `a:1`*
`ratio(a, b)` | `a: number`, `b: number` | `ratio`| *constructs the `ratio` `a:b`. `a` and `b` must be positive.*
`et(a)` | `a: any` | `et`| *converts `a` to an `et` with an equal division of the octave into 12 parts.*
`et(a, b)` | `a: any`, `b: number` | `et`| *converts `a` to an `et` with an equal division of the octave into `b` parts. if `a` is a `number`, constructs the `et` `a#b`.*
`et(a, b, c)` | `a: any`, `b: number`, `c: interval` | `et`| *converts `a` to an `et` with an equal division of the "octave" into `b` parts. `c` specifies the size of the octave.*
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
`inverse(a)` | `a: any [except freq]` | `typeof a` | *turns an ascending `interval` into descending, and vice versa. same with positive and negative numbers.*
`normalize(a)` | `a: interval` | `typeof a` | *transposes `a` so that it is between a unison and an octave*
`random()` | | `number` | *generates a random number between 0 and 1.*
`random(a)` | `a: number`| `list`| *generates a list of `a` random numbers between 0 and 1.*
`round(a)` | `a: any` | `typeof a [or et]` | *rounds a value to the nearest integer:<ul><li>`et`: rounds the numerator</li><li>`cents`: rounds the number of cents</li><li>`freq`: rounds the frequency in hz</li><li>`ratio`: rounds to the closest `et` in base 12</li></ul>*
`floor(a)` |`a: any` | `typeof a [or et]` | *like `round()`, but always rounds down*
`ceil(a)` |`a: any` | `typeof a [or et]` | *like `round()`, but always rounds up*
`abs(a)` | `a: any` | `typeof a` | *turns all descending `intervals` into ascending `intervals`, and negative values into positive values*

also included are the functions `max`, `min`, `sin`, `cos`, `tan`, `asin`, `acos`, `atan`, `log`, `exp`, and `sqrt`, which only operate on `numbers`.

## playback and analysis functions
function | input type(s) | return type(s) | description
---|:---:|:---:|---|
`play(...args)` | `args: any`| | *Only one argument is required, though any number of arguments may be passed **in any order**. `Lists` are "flattened", with elements treated as separate arguments.<ul><li>`freq` and `number`: plays back a certain frequency</li><li>`ratio`: plays back as an `interval` relative to the first argument of type `note` (or middle c, `261.63hz`, if none).</li><li>`et` and `cents`: if `< #15`, is treated as an `interval` like a `ratio`. Otherwise it's treated as a `note` and played back at its `freq` value</li><li>`waveshape`: determines the timbre</li></ul>*
`approxpartials(...args)` | `args: any [except ratio]`| `'(freq, list<ratio>)`| *calculates the fundamental (as a `freq`) and the closest partials within `50c` (as a `list` of `ratios`) of the given arguments. input `lists` are flattened.*
`simplify(a)` | `a: interval` | `ratio` | *makes `a` into a simpler `ratio` (lower denominator)*
`simplify(a, b)` | `a: interval`, `b: interval`| `ratio`  | *makes `a` into a simpler `ratio` that is less than `b` away from it. if no such `ratio` exists, `a` will still be incrementally simplified.*
`just(...args)` | `args: any` | `typeof args` | *justly tunes a pitch collection by rounding to partials that are less than `50c` away. like `approxpartials()`, but `just()` converts the result to the same type as the input.*
`closest(a)` | `a: interval\|list` | `list` | *if `a` is a `ratio` returns a `list` of 5 nearby `et`'s, ordered by least error. if `a` is a `list` of `intervals`, returns a `list` of 5 `numbers` of `et` bases that best fit the input, ordered by least error. if `a` is an `et`, returns a `list` of 5 nearby `ratios` within `30c`, ordered by denominator.*
`closest(a, b, c)` | `a: interval\|list`, `b: interval\|number`, `c: interval\|number` | `list` | *like `closest(a)`, but with arguments that specify the `interval` within which to search (defaults to `30c`) and the `number` of elements in the returned `list` (defaults to 5). they may be passed in **either order**.*

## Lists

### List Mapping
For many functions/operators, if a `list` is given as the first argument, that function will map to each element in the `list`:
- `fn('(a, b, c))` will evaluate to `'( fn(a), fn(b), fn(c) )`.
- For example, `freq('(#69, 440, 6900c))` yields `'(440hz, 440hz, 440hz)`.

### Elementwise List Operations
Some functions/operators can take multiple `lists` of the same size as input and apply the function across the `lists`:
- `fn('(a1, a2, a3), '(b1, b2, b3))` will evaluate to `'( fn(a1,b1), fn(a2,b2), fn(a3,b3) )`.
- For example, `ratio('(1, 2, 3), '(4, 5, 6))` yields `'(1:4, 2:5, 3:6)`.