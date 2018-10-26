This example implementation uses picorv32 core as "example cpu/soc" - this implementation does not pass all requirements but can be used as getting started design. Initial testing before porting was done with Vivado

## Simulation with Xilinx Vivado
\picorv32\scripts\quartus\system.v 
was taken as TOP level, then picosoc.v was renamed to early_picosoc.v to make Vivado to include the verilog files in correct order. There is a problem currently that using manual compile order disables RTL modules in Block Design.
![](https://github.com/micro-FPGA/riscv-contest-2018/blob/master/doc/images/picorv32_tb_LED_only.png)

LED connected to mem address bit 11, only minimal change in the system.v file was needed.

![](https://github.com/micro-FPGA/riscv-contest-2018/blob/master/doc/images/picorv32_I-ADD-01_sim_PASS.png)
RV32I Compliance test "I-ADD-01" is executing in simulator, we can see that picorv32 passes the test, the LED will settle down at high level. During the executing we see RAM access activity on the LED.

## Testing with Xilinx FPGA
![](https://github.com/micro-FPGA/riscv-contest-2018/blob/master/doc/images/picorv32_bd_LED.png)

First try - LED is off? Are clock and reset correct? Adding VIO and ILA.
![](https://github.com/micro-FPGA/riscv-contest-2018/blob/master/doc/images/picorv32_bd_LED_VIO_ILA.png)

Clock is running and external Reset from the board is high! And when toggling the reset to picorv32 from VIO it runs the compliance test in FPGA and the LED is lit!

Vivado synthesis did infer correct RAM and loaded the content using verilog $readmem as well.

## Porting to Radiant
Taking the exact same verilog files that worked with Vivado in simulation and with real hardware to Lattice Radiant. 

The early_picosoc.v renaming trick works here too, using manual compile order is not needed. But trying to synthesize causes problems:

Problems:
1. Both LSE and Synplify can not not infer the memory defined in verilog correctly
2. EBR based 32 bit wide block RAM generated with Radiant does not have byte write signals

So we need to create our own RAM blocks using verilog primitives, or use read only boot ROM or use XiP from external SPI Flash.

Trying to simulate using thee free simulator bundled with Radiant (Aldec), getting as far as:
> Error: VCP2000 src/picorv32.v : (1465, 9): Syntax error.

TIP: If you think you need to use simulator for your Lattice optimized version of your SoftCPU make sure Aldec simulator does understands your verilog code.

Quick hack, disabling the RAM writes makes the design to pass synthesis with Radiant/LSE. Well the test case should fail now of course as all RAM writes go to dev0. But at least it possible to generate a bitfile for the FPGA and configure the UP5K on MDP. 

Attempt to debug with Reveal gets as far as:
>ERROR - ERROR: core0 incorrect pattern readout.

TODO, next steps:

Memory map should be split into ROM and RAM, then it would be possible to define ROM in vendor neutral verilog and use $readmem to load the RISCV code. RAM should be implemented using SPRAM primitives.







