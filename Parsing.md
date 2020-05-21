Calc parses, converting strings to [Expression Trees](https://github.com/Avid29/Calc/wiki/Expression-Trees).

Parsing is done character by character with a state machine and a progressively built tree. The parser contains a progress ``cache_``, ``state_``, ``tree_``, and ``parenthesis_depth``. The ``cache_`` is a ``string``, used for incomplete function names and multi-digit numbers between character parsing. The ``state_`` gives the context the parser is currently at. For example, a ``'-'`` after a number means subtract what comes next. Meanwhile, a ``'-'`` after a ``'*'`` means the next value should be inversed (multiplied by ``-1``).

[Sample: 2+20](https://github.com/Avid29/Calc/wiki/Basic-addition-parsing-walkthrough)

When parsing more complex expressions with many operations the parser will work with the [expression tree](https://github.com/Avid29/Calc/wiki/Expression-Trees) object, using the ``active_node``. The ``active_node`` is the most recent [operator node](https://github.com/Avid29/Calc/wiki/Operator-nodes) to be touched, or was selected when combining [nary operator nodes](https://github.com/Avid29/Calc/wiki/Operator-nodes#nary). When a new node is added to the tree, it can go above or below the ``active_node``. The position is determined by the [priority](https://github.com/Avid29/Calc/wiki/Priorities). Values have the highest priority and will always be added as a child of the ``active_node``. Operators will walk the ``active_node`` up until either they become root, there's a node with [override priority](https://github.com/Avid29/Calc/wiki/Priorities#override-priority), or they have an equal or lower [priority](https://github.com/Avid29/Calc/wiki/Priorities) than a the new ``active_node``. After being added, the [operator node](https://github.com/Avid29/Calc/wiki/Operator-nodes) will be become the new ``active_node``.

[Sample: x+(3x+5*x)](https://github.com/Avid29/Calc/wiki/Parenthesis-priority-parsing-walkthrough)

Each function needs to be parsed differently. As a result, each function has its own parser. These parsers implement the [function parser interface](https://github.com/Avid29/Calc/wiki/Function-parser). While parsing a function, the root parser is in the function state.

[Sample: 5*\sin{5x+\sin{10}}](https://github.com/Avid29/Calc/wiki/Sinusoidal-parsing-walkthrough)