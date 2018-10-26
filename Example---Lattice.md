This example implementation uses picorv32 core as "example cpu/soc" - this implementation does not pass all requirements but can be used as getting started design. Initial testing before porting was done with Vivado

## Simulation with Xilinx Vivado
\picorv32\scripts\quartus\system.v 
was taken as TOP level, then picosoc.v was renamed to early_picosoc to make Vivado to include the verilog files. There is a problem currently that when using manual compile order RTL modules in Block Desing can not be used.

## Testing with Xilinx FPGA


## Porting to Radiant



