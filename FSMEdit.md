Note: This feature is a work-in-progress. The generated Verilog code is not valid and Mealy machine support is still not finished. Use at your own discretion.
***

![FSMEdit](https://github.com/Cloud-V/Documentation/raw/master/Resources/fsmedit.png)

FSMEdit is a finite state machine editor that can compile finite state machines to Verilog.

There are four tabs on the top.

## Designer
* **To create a state**, double click anywhere. Double click again to make it the default (reset) state.
* If a state is clicked once, **text editing** is enabled. In a Moore machine, to **define the output**,a forward slash (/) is placed after the state's name preceding an assignment statement. The assignment statement will be copied verbatim to Verilog, so multiple assignments are unsupported at this point in time.
* The delete button **deletes states**. Backspace will alter the state's text.
* **Adding a transition** involves shift dragging a state to another state.
* Clicking on a transition allows for **text editing** as well, first the condition for said transition (again, copied verbatim to Verilog- usually, name or ~name will suffice) and if it's a Mealy machine, a forward slash (/) and then an assignment statement, which should also be moved verbatim to Verilog.

## Compile
![FSMEdit Compiler Fields](https://github.com/Cloud-V/Documentation/raw/master/Resources/fsmcompile.png)

There are fields that are needed to assist with the compilation of the finite state machine, which are to be filled according to the project. Inputs and outputs are comma-delimited.

## Output
After compilation, FSMEdit generates read-only Verilog code. The "Export to Verilog" can then generate a new Verilog module representative of the generated finite state machine. There may be minor issues with output generations and synchronous resets; fixing those is advised.

## Help
A summarized version of the Designer help as written above.

# Acknowledgement
FSMEdit is based off [Evan Wallace's Finite State Machine Designer](https://github.com/evanw/fsm/).

```
 Finite State Machine Designer (http://madebyevan.com/fsm/)
 License: MIT License (see below)

 Copyright (c) 2010 Evan Wallace

 Permission is hereby granted, free of charge, to any person
 obtaining a copy of this software and associated documentation
 files (the "Software"), to deal in the Software without
 restriction, including without limitation the rights to use,
 copy, modify, merge, publish, distribute, sublicense, and/or sell
 copies of the Software, and to permit persons to whom the
 Software is furnished to do so, subject to the following
 conditions:

 The above copyright notice and this permission notice shall be
 included in all copies or substantial portions of the Software.

 THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND,
 EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES
 OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND
 NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT
 HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY,
 WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING
 FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR
 OTHER DEALINGS IN THE SOFTWARE.
```