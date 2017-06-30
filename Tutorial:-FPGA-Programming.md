This tutorial shows how to do basic FPGA programming with Cloud V.

Currently, the following FPGA boards are supported:
* Lattice iCEStick Evaluation Kit
* Lattice iCE40-HX8K Breakout Board
* NANDLand GoBoard (Untested)
* Olimex iCE40HX1K-EVB (Untested)

Cloud V runs the open source [icestorm toolchain](https://github.com/cliffordwolf/icestorm) under the hood.

# Setting up your project
To synthesize an FPGA bitstream on Cloud V, you need:

* A valid Verilog top module
* A pin constraints file

## Creating the Verilog top module
In the [[Workspace]], create a new Verilog module and set it as a top module by right clicking your module from the drop down list in the Verilog file:

![Setting as Top Module](https://github.com/Cloud-V/Documentation/blob/master/Resources/topmodule.png)

Here is the code for the example top module shown here:

```verilog
module LightUp (clk, ledArray);
    input clk;
    output [7:0] ledArray;
    reg [31:0] counter = 32'b0;

    assign ledArray[7:0] = counter[25:18];
    
    always @ (posedge clk) begin
        counter <= counter + 1;
    end
endmodule
```
Luckily, icestorm supports initialization in the manner shown above, so there is no need for a reset signal. You can also use an initial begin block if that's your cup of tea. 

Next, you need to create a pin constraints file. You need a pinout of the board for this:

* For the iCEStick, the lovely people over at pighixxx.com have already mapped a pinout [here](http://www.pighixxx.com/test/2016/02/icestick-pinout). <span style="color: #FF0000;">**DO NOT USE ANY PINS MARKED WITH "FTDI" UNLESS YOU ARE *ABSOLUTELY* SURE OF WHAT YOU ARE DOING OR YOU MAY RENDER THE DEVICE INOPERABLE.**</span>
* For the Breakout Board, conveniently, the names on the board are the names you want! The LEDs, however, do share pins with the GPIO (from left to right): `B5, B4, A2, A1, C5, C4, B3, C3`. Oh, and the clock is at `J3`.

Creating the file is straightforward. First you pick your board...

![Picking a board](https://github.com/Cloud-V/Documentation/blob/master/Resources/pcfboard.png)

...then you specify the pins.

![Specifying the pins](https://github.com/Cloud-V/Documentation/blob/master/Resources/pcfpins.png)

And voila. Your project is ready.

# Generating a Bitstream
From the top menu, Project > Generate Bitstream.

![Generate Bitstream menu](https://github.com/Cloud-V/Documentation/blob/master/Resources/generatebitstream.png)

From here, you can pick a constraints file (you could have multiple per project for multiple boards or whatever the case may be) and just press generate.

In the "build (read-only)" folder of your repository, a file called <TopModule>.bin should have been generated. Right click it and download it.

# Programming
There are a couple ways you could go about programming the FPGA. Programming is not integrated into Cloud V as that would require a native browser extension of some kind that may introduce security issues, but there are a lot of offline tools.

The first is [Lattice iCECube 2](http://www.latticesemi.com/iCEcube2) but apparently it is not the most well-documented piece of software and it is still a pain to install, which rules it out as the favourable option for Cloud V.

The second is iceprog. A part of icestorm, [iceprog](https://github.com/cliffordwolf/icestorm/tree/master/iceprog) is the metaphorical last piece of the puzzle in the toolchain. You will need iceprog installed locally on your machine, which is a terminal-based tool.

To program with iceprog, in the terminal, connect your FPGA board and:

```bash
   #For SPI Flash Programming
   iceprog <TopModule>.bin
   #For SRAM Programming (Not available on all boards)
   iceprog -S <TopModule>.bin
```

The last is [Malice for iceprog](https://github.com/Skyus/Malice). This is a GUI frontend for iceprog that was developed by one of the Cloud V researchers (read: myself) that makes things a little more friendly and puts up appropriate warnings/configuration instructions for the FPGA boards. Currently, it's available for Linux and is in alpha for macOS. Windows should be coming soon enough.

(In progress.)
