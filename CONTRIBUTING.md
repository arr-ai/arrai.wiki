
Print the treeview of a piece of arrai code:
```bash
wbnf t --tree --input examples/simple/simple.arrai --grammar syntax/arrai.wbnf --start expr
```

```
// arrai code
1
// treeview
expr ‣ ... ‣ NUM
└── 0‣1
```

```
// arrai code
41 + 1
// treeview
expr
└── expr
    ├── expr ‣ ... ‣ NUM
    │   └── 0‣41
    ├── binop
    │   └── 3‣+
    └── expr ‣ ... ‣ NUM
        └── 5‣1
```

```
// arrai code
"123456789"
// treeview
expr ‣ ... ‣ STR
└── 0‣`"123456789"`
```

```
// arrai code
"123456789" count
// treeview
expr
└── expr
    ├── expr ‣ ... ‣ STR
    │   └── 0‣`"123456789"`
    └── count
        └── 12‣count
```

```
// arrai code
1
// treeview
expr ‣ ... ‣ NUM
└── 0‣1
```

```
// arrai code
[1, 2, 3]
// treeview
expr
└── expr
    ├── 0‣"["
    ├── array
    │   ├── item ‣ expr ‣ ... ‣ NUM
    │   │   └── 1‣1
    │   ├── 2‣","
    │   ├── item ‣ expr ‣ ... ‣ NUM
    │   │   └── 3‣2
    │   ├── 4‣","
    │   └── item ‣ expr ‣ ... ‣ NUM
    │       └── 5‣3
    └── 6‣"]"
```

```
// arrai code
{1, 2, 3}
// treeview
expr
└── expr
    ├── 0‣"{"
    ├── set
    │   ├── elt ‣ expr ‣ ... ‣ NUM
    │   │   └── 1‣1
    │   ├── 2‣","
    │   ├── elt ‣ expr ‣ ... ‣ NUM
    │   │   └── 3‣2
    │   ├── 4‣","
    │   └── elt ‣ expr ‣ ... ‣ NUM
    │       └── 5‣3
    └── 6‣"}"
```

```
// arrai code
[1,2,3,4] >> .^2
// treeview
expr
├── expr
│   └── expr
│       ├── 0‣"["
│       ├── array
│       │   ├── item ‣ expr ‣ ... ‣ NUM
│       │   │   └── 1‣1
│       │   ├── 2‣","
│       │   ├── item ‣ expr ‣ ... ‣ NUM
│       │   │   └── 3‣2
│       │   ├── 4‣","
│       │   ├── item ‣ expr ‣ ... ‣ NUM
│       │   │   └── 5‣3
│       │   ├── 6‣","
│       │   └── item ‣ expr ‣ ... ‣ NUM
│       │       └── 7‣4
│       └── 8‣"]"
└── arrow
    ├── ARROW
    │   └── 10‣>>
    └── expr
        └── expr
            ├── expr ‣ ... ‣ IDENT
            │   └── 13‣.
            ├── rbinop
            │   └── 14‣^
            └── expr ‣ ... ‣ NUM
                └── 15‣2
```

```
// arrai code
{1,2,3,4} => .^2
// treeview
expr
├── expr
│   └── expr
│       ├── 0‣"{"
│       ├── set
│       │   ├── elt ‣ expr ‣ ... ‣ NUM
│       │   │   └── 1‣1
│       │   ├── 2‣","
│       │   ├── elt ‣ expr ‣ ... ‣ NUM
│       │   │   └── 3‣2
│       │   ├── 4‣","
│       │   ├── elt ‣ expr ‣ ... ‣ NUM
│       │   │   └── 5‣3
│       │   ├── 6‣","
│       │   └── elt ‣ expr ‣ ... ‣ NUM
│       │       └── 7‣4
│       └── 8‣"}"
└── arrow
    ├── ARROW
    │   └── 10‣=>
    └── expr
        └── expr
            ├── expr ‣ ... ‣ IDENT
            │   └── 13‣.
            ├── rbinop
            │   └── 14‣^
            └── expr ‣ ... ‣ NUM
                └── 15‣2
```

```
// arrai code
{(a:1, b:2), (a:2, b:3)}
// treeview
expr
└── expr
    ├── 0‣"{"
    ├── set
    │   ├── elt ‣ expr
    │   │   └── expr
    │   │       ├── 1‣"("
    │   │       ├── tuple
    │   │       │   ├── pairs
    │   │       │   │   ├── name ‣ IDENT
    │   │       │   │   │   └── 2‣a
    │   │       │   │   ├── 3‣":"
    │   │       │   │   └── v ‣ expr ‣ ... ‣ NUM
    │   │       │   │       └── 4‣1
    │   │       │   ├── 5‣","
    │   │       │   └── pairs
    │   │       │       ├── name ‣ IDENT
    │   │       │       │   └── 7‣b
    │   │       │       ├── 8‣":"
    │   │       │       └── v ‣ expr ‣ ... ‣ NUM
    │   │       │           └── 9‣2
    │   │       └── 10‣")"
    │   ├── 11‣","
    │   └── elt ‣ expr
    │       └── expr
    │           ├── 13‣"("
    │           ├── tuple
    │           │   ├── pairs
    │           │   │   ├── name ‣ IDENT
    │           │   │   │   └── 14‣a
    │           │   │   ├── 15‣":"
    │           │   │   └── v ‣ expr ‣ ... ‣ NUM
    │           │   │       └── 16‣2
    │           │   ├── 17‣","
    │           │   └── pairs
    │           │       ├── name ‣ IDENT
    │           │       │   └── 19‣b
    │           │       ├── 20‣":"
    │           │       └── v ‣ expr ‣ ... ‣ NUM
    │           │           └── 21‣3
    │           └── 22‣")"
    └── 23‣"}"
```

`""` = `[]` = `{}`
They are just different representations of the same value - the empty set.
Also note that dictionaries, `{1: 2, 10: 11}` are also sets, and the empty dictionary, `{}`, is the empty set.
So there's no question about whether `{}` means the empty set or the empty dictionary. There is no difference.

