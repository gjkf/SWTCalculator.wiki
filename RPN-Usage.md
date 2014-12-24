It isn't usual to use an `RPN calculator`, so I thought to make a quick guide on that.

RPN stands for `Reverse Polish Notation`. Every operator follows all of its operands.

Let's say we want to add 3 and 4. One would write `3 4 +` rather than `3 + 4`. If there are multiple operations, the operator is given immediately after its second operand; so the expression written `3 − 4 + 5` in conventional notation would be written `3 4 − 5 +` in `RPN`: 4 is first subtracted from 3, then 5 added to it. An advantage of RPN is that it obviates the need for parentheses that are required by infix. While `3 − 4 × 5` can also be written `3 − (4 × 5)`, that means something quite different from `(3 − 4) × 5`. In postfix, the former could be written `3 4 5 × −`, which unambiguously means `3 (4 5 ×) −` which reduces to `3 20 −`; the latter could be written `3 4 − 5 ×` (or `5 3 4 − ×`, if keeping similar formatting), which unambiguously means `(3 4 −) 5 ×`.

I hope this clarifies how to use a `RPN` calculator. The nice thing is that using my calculator you can see how the operands "move" while typing more operands.