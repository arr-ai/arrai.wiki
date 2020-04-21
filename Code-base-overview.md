```
.
├── cmd
│   └── arrai    - cli
├── docs         - reference docs
├── engine       - database execution engine
├── examples     - what it says
│   ├── ...
├── rel          - relational type system
├── syntax       - language parser and compiler
├── tools
│   └── module   - module system
└── translate    - external format translators
```

In greater depth:

## engine

Implements a trivial in-memory database system comprising:

- A single arr.ai value that evolves via transform expressions passed in
- Allows subscribers to observe expressions against that value

## rel

TODO

## syntax

TODO

## module

TODO

## translate

TODO
