This is a brain-dump of some ideas (some quite speculative) on implementing vector and matrix operations in arr.ai:

```
{|i, j, v|
 (1, 1, 3)
 (1, 2, 4)
 (2, 1, 3)
 (2, 2, 4)}

let a = {|i,j,v| ("dog", "cat", 23)};
let b = {|i,j,v| ("cat", "mouse", 34)};

let sum = \a <: **{|i,j,v|...} \b <: **{|i,j,v|...}
    a=>(:.*, x:.v) <&> b=>(:.*, y:.v)
    => (:.i, :.j, v: .x + .y);

let mul = \a <: {|i,j,v|...} \b
    a=>(:.i, z:.j, x:.v) <&> b=>(z:.i, :.j, y:.v)
    nest ~|i,j|n
    => (:.i, :.j, v:n sum(.x * .y))
    where .v != 0;

(x => 2 * x)(3) => 6
(\x 2 * x)(3)

3 -> \x 2 * x
let x = 3 in 2 * x
\x = 3 2 * x

\x -> \y -> x * y

// Macros?
let sum =
    arrai.IDENT -> \id
    \$id:row \$id:col \$id:val
        let [x, y, ...] = unique_idents();
        \a <: {|$row, $col, $val|...}
        \b <: {|$row, $col, $val|...}
            a=>(:.*, $x:.$val) <&> b=>(:.*, $y:.$val)
            => (:.$row, :.$col, $val: .$x + .$y));

sum(i,j,v)(a);

// More powerful
let sum =
    \$dims <: arrai.PARAMS
    \$val <: arrai.IDENT
        let [x, y, ...] = unique_idents();
        \a <: {|{%dims%}, $val|...}
        \b <: {|{%dims%}, $val|...}
            a=>(:.*, $x:.$val) <&> b=>(:.*, $y:.$val)
            => (:.*, $val: .$x + .$y));

let mul = \a \b
    a=>(:.i, z:.j, x:.v) <&> b=>(z:.i, :.j, y:.v)
    nest ~|i,j|n
    => (:.i, :.j, v:n sum(.x * .y))
    where .v != 0;
```