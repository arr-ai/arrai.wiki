Below are some thoughts on syntax for referencing external packages.

(In the following, `->` is a function body delimiter like Javascript's `=>`,
not a transform operator as per current language syntax.)

```sh
# Pack
\x -> (:x)                          # Tuple (x: x)
\t -> (:t.*, x: t.x+1)              # Tuple with all t attributes, but new x

# Unpack
\(:x) -> x                          # = \t -> t.x
\(:*) -> x + y                      # = \t -> t.x + t.y

# "//" denotes a package reference.
//.                                 # Standard library as tuple
//.math                             # Standard math library as tuple
//.math.sin                         # Standard math library sin function

//.math.sin(x)
# Other ways to compute sin x...
\//.=(:math) -> math.sin(x)         # Unpack math.
\//.math=(:*) -> sin(x)             # Unpack all from math.

# After "//" (except "//."), "/" means "." until the first "." after the first "/".
# This allows package paths to be used as follows:
//github.com/nlp/english.parse("The rain in spain falls mainly on the plain.")
```
