Brainfunct is a programming language based on brainf***. It has many "enhanced" features such as more loops, multiple tapes, and functions!
Features (not in normal BF, will add pages with more detail later):

(code): loop over the input

{name|code}: define a function

/name|code\: define a block (like a function but on the sames tapes as main code)

<function/block name><number of args>: call a function/block. Builtins are: less, greater, lesseq, greatereq, eq, neq

&+ (as a regex, &, &&, &&&&): breaks out of a loop, ends code if there are no more loops

!: ends program

`: live input, one character, stores ascii value. Normal input tokes from inp variable in interpreter.py

~: same as ` but witha number instead of ascii character

_: live output, normal output outputs at the end of the program'

=: same as _ but with a number

[|]([0-9]+) (as a regex, |0, |1, |55): gets the nth nested iteration value, added with ()
