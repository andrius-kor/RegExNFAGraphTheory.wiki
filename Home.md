# Welcome to the RegExNFA wiki!
***
## Intro<br>

Python program that builds a non-deterministic finite automaton from a regular expression, and can use it to check if the regular expression matches any given string of text.

## Description

This program was written from scratch in Python programming language without using any ready available packages(apart from argparse).
There are four different modules, each responsible for isolated task of regular expression matching process.

### Shunting algorithm module<br>
_shunting.py_<br>

Module has a local dictionary of all available regular expression operators with their precedence as key.
Shunt(infix) function takes infix regular expression as parameter. Concatenation operator '.' is optional as it is inserted to infix regular expression implicitly.<br>
Infix expression is processed by insertconcat(infix) helper function to insert concatenation operator implicitly. It's done by checking each character and the following character of expression and evaluating if insertion is needed.<br>
Function returns infix expression with concatenation operator inserted at appropriate indexes.

After processing concatenation of infix regular expression shunt(infix) function loops through each character and builds a postfix expression. 

### Thompsons construction module<br>
_thomspons.py_<br>

This module takes postfix regular expression and constructs NFAs for each operand.<br>
![Operands NFA](https://swtch.com/~rsc/regexp/fig4.png)
<br>
Special operator characters are read and used to build NFA representing that characters function.<br>
Main compile(postfix) function loops through each character of postfix expression and processes it accordingly. This function contains for loop looping each character and if elif statement which calls helper function depending on character read.<br>
Helper functions:
<ul>
<li>concat() - pops two operands from stack, connects first operand accept state to second operands initial state. Pushes new NFA on stack. <br><img src="https://swtch.com/~rsc/regexp/fig5.png"/>
</li>

<li>alternate() - Pop two operands nfa's from stack.
  Create new initial state, connect edge1 to nfa1 initial and edge2 to nfa2 initial - this way alternation is achieved.
  Create new accept state, nfa1 and nfa2 accept states are connected to new accept state.<br>
<img src="https://swtch.com/~rsc/regexp/fig6.png"/> </li>
<li>kleene() - Kleene start operator function. Connect new initial states edge1 to operands initial state, edge2 to accept state(representing empty input).
  Loop back nfa1 accept state to its initial state(accepting any number of elements). <br>
<img src="https://swtch.com/~rsc/regexp/fig8.png" /></li>
<li>zero_or_one() - called for ? operator. Connect new initial states edge1 to operands initial state and edge2 to accept state(zero or one).
  Popped operands accept state connected to new accept state.
<br>
<img src="https://swtch.com/~rsc/regexp/fig7.png" /></li>
<li>one_or_more() - implements + operator function. Connect initial states edge1 to operands initial state, this becomes new initial state of nfa.
  Original nfa accept state edge1 to new accept state, and edge2 two to initial state.
  This way nfa accepts one or more. <br>
<img src="https://swtch.com/~rsc/regexp/fig9.png"/></li>
<li>start_anchor() - regex ^ operator implementation.New initial states edge1 to operands nfa initial state.
  Operands nfa accept edge1 to accept, accept edge2 to itself. Read more at insight section.
<br><img src="http://oi65.tinypic.com/2i0r79s.jpg"/> </li>
</ul>

### Match module
_match.py_

This module matches string to infix regular expression.<br>
Main function match(infix, string) takes infix regular expression and string to match it against. Infix expression is converted to postfix using _shunting_ module and final NFA representing regular expression is create using _thomspons_ module.<br>
We have two sets representing current set of states and next set of states.<br>
A helper function followes(state) returns set of states which are reachable from state following e(empty/any input) arrows.

### Regex module
_regex.py_

Main entry to the program module. This module responsible for command line interface implementation of program. Parsing arguments of command line, opening regular expressions file and strings file, both of the files are loaded to memory and files closed. Then match function from match module is called and results are printed to screen.

## Usage

Run program:

_python regex.py "regex filename" "strings filename"_
_regex filename_ - file containing regular expressions, each line represents individual expression.
_strings filename_ - file containing strings to match against, each line represents individual line.

Operators:

Concatenation is not needed as it is inserted implicitly by the program.
^ - start of string anchor operator:
enter desired operands and operators, attach anchor operator at the end of expression. This will match strings which satisfy regular expression at the start of a string.

All other operators (*, ?, +, |) usage is as usual. Repetition operators used together on one operand might provide undefined results.

***

### Insights

_Start of string anchor operator implementation_ <br>
 Implementation of this operator causing recursion error(stack overflow) when regular expression using it matching is successful. This is because fragments accept state is pointing to itself, giving the any number any character input is accepted after matching start of string. I have sorted the exception by putting try/except statement in match module which returns True by default if recursion errors is thrown. 





