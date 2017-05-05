![FSMEdit](https://github.com/Skyus/CloudV-Documentation/raw/master/Resources/fsmedit.png)

FSMEdit is a finite state machine editor that can compile finite state machines to Verilog.

There are four tabs on the top.

## Designer
The designer may seem complicated when you see it for the first time, but it is incredibly simple:

* **To create a state**, double click anywhere. Double click it again to make it the default (reset) state.
* If you click a state once, it **edits its text**. In a Moore machine, to **define the output**,a forward slash (/) is placed after the state's name precending an assignment statement. The assignment statement will be moved verbatim to Verilog, so multiple assignments are not possible at this point in time.
* The delete button **deletes states**. Backspace will alter the state's text.
* **Adding a transition** involves shift dragging a state to another state.
* Clicking on a transition allows for **text editing** as well, first the condition for said transition (again, copied verbatim to Verilog- usually, name or ~name will suffice) and if it's a Mealy machine, a forward slash (/) and then an assignment statement, which will also be moved verbatim to Verilog.

## Compile
![FSMEdit Compiler Fields](https://github.com/Skyus/CloudV-Documentation/raw/master/Resources/fsmcompile.png)

There are fields you need to fill to assist with the compilation of the finite state machine. There is no magic here: Just fill the fields as you see fit. Inputs and outputs are comma-delimited.

## Output
After you compile, FSMEdit generates read-only Verilog code. You may then copy this code to a Verilog module for use in your project.

## Help
Basically a summarized version of the Designer help as written above.