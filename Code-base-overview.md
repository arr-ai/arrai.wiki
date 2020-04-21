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

This feature was the original motivation for arr.ai, but it is not relevant to our current efforts to drive arr.ai towards being a general purpose data transformation language.

## rel

TODO

## syntax

TODO

## module

TODO

## translate

TODO
