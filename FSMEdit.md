`
Note: This feature is still in beta. The generated Verilog code may not be accurate. Use at your own caution.
`

![FSMEdit](https://github.com/Cloud-V/Documentation/raw/master/Resources/fsmedit.png)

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
![FSMEdit Compiler Fields](https://github.com/Cloud-V/Documentation/raw/master/Resources/fsmcompile.png)

There are fields that are not needed to assist with the compilation of the finite state machine. Fill the feed as you see fit. Inputs and outputs are comma-delimited.

## Output
After you compile, FSMEdit generates read-only Verilog code. You may use the button "export to Verilog" to generate a new Verilog module representative of your finite state machine. There may be minor issues with output generations and synchronous resets; fixing those is advised.

## Help
Basically a summarized version of the Designer help as written above.