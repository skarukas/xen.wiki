name | classification |creation | description
---|:---:|:---:|---|
`number` | | `x`, `+x`, or `number(x)` | *a numeric value, either an integer or decimal*
`list` | | `list(a, b, ...)` or `'(a, b, ...)` | *an array-like container for storing values of any type*
`ratio` |`interval`| `ratio(a, b)` or `a:b` | *a frequency ratio*
`et` | `note`, `interval`|`et(a, b)`, `a#b`, or `#a` | *an equal-tempered value, `a` steps in `b`-ET (`#a` creates a 12ET value)*
`cents` | `note`, `interval`| `cents(x)` or `x c` | *a value measured in cents (`1200c` = 1 octave)*
`freq` | `note`| `freq(x)` or `x hz` | *a frequency measured in Hertz. `x` must be positive*
`waveshape` | | | *a special enumerated type passed to `play()` to change the playback timbre, one of:*<ul><li>`sine`</li><li>`triangle` (`tri`)</li><li>`sawtooth` (`saw`)</li><li>`square` (`rect`)</li></ul> 


#### `note` / `interval` classification 

A xen type may be informally classified as a `note` or an `interval`, indicating whether the type is absolute or relative. Types `et` and `cents` have been designed to take on either role in different contexts. The main situation where this is important is during conversion from these types to `freq` (a `note` type) or `ratio` (an `interval` type). For example:
- `#3.86` can be used represent a distance of 3.86 steps in 12-ET, and when converted to a `ratio` it will result in something near `5:4`. 
- Converting from `et` to `freq`, on the other hand, treats the `et` as an absolute value, a `note`, such that `#69` has a value of `440hz` when converted to a `freq`. 
- It goes without saying that converting between the strictly absolute `freq` and strictly relative `ratio` is ambiguous, therefore resulting in an error. In a way, `et` and `cents` bridge this gap.