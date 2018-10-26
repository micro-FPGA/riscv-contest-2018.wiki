This example implementation uses picorv32 core as "example cpu/soc" - this implementation does not pass all requirements but can be used as getting started design. Initial testing before porting was done with Vivado

## Simulation with Xilinx Vivado
\picorv32\scripts\quartus\system.v 
was taken as TOP level, then picosoc.v was renamed to early_picosoc.v to make Vivado to include the verilog files in correct order. There is a problem currently that using manual compile order disables RTL modules in Block Desing.

## Testing with Xilinx FPGA
todo

## Porting to Radiant
Taking the exact same verilog files that worked with Vivado in simulation and with real hardware to Lattice Radiant. 

The early_picosoc.v renaming trick works here too, using manual compile order is not needed. But trying to synthesize causes problems:

Problem 1: Both LSE and Synplify can not not infer the memory defined in verilog.
Problem 2: 32 bit wide block RAM generated with Radiant does not have byte write signals.

So we need to create our own RAM blocks using verilog primitives, or then use read only boot ROM.










