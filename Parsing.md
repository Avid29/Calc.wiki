Calc parses, converting strings to [Expression Trees](https://github.com/Avid29/Calc/wiki/Expression-Trees).

Parsing is done character by character with a state machine and a progressively built tree. The parser contains a progress ``cache_``, ``state_``, ``tree_`` and ``parenthesis_depth``. The ``cache_`` is a ``string``, used for incomplete function names and multi-digit numbers between character parsing. The ``state_`` gives the context the parser is currently at. For example, a ``'-'`` after a number means subtract what comes next. Meanwhile, a ``'-'`` after a ``'*'`` means the next value should be inversed (multiplied by ``-1``).

[Sample: 2+2](https://github.com/Avid29/Calc/wiki/Basic-addition-parsing-walk-through)