It is possible to use vendor neutral verilog for initial testing - compliance tests are pretty small they would fit into LUT ROM. For Dhrystone or Zephyr some RAM init or XiP solution must be chosen. When using UART Bootloader or XiP from SPI Flash all code can remain vendor neutral. All other options involve the use of the hard IP Blocks in SmartFusion2/IGLOO2.

Take the exact same code as in [Lattice Example](https://github.com/micro-FPGA/riscv-contest-2018/wiki/Example-Lattice) Create Libero Project and add the verilog files, then create default testbench, and click simulate, open memory view and preload your RISCV code, add LED to wave and run simulation.

![](https://github.com/micro-FPGA/riscv-contest-2018/blob/master/doc/images/libero_modelsim.png)

And you see how picorv32 is passing I-ADD-01 compliance test. This valid and working Microsemi project now, well you need work out how to bootstrap the RAM.