It is possible to use vendor neutral verilog for initial testing - compliance tests are pretty small they would fit into LUT ROM. For Dhrystone or Zephyr some RAM init or XiP solution must be chosen. When using UART Bootloader or XiP from SPI Flash all code can remain vendor neutral. All other options involve the use of the hard IP Blocks in SmartFusion2/IGLOO2.

Take the exact same code as in [Lattice Example](https://github.com/micro-FPGA/riscv-contest-2018/wiki/Example-Lattice) Create Libero Project and add the verilog files, then create default testbench, and click simulate, open memory view and preload your RISCV code, add LED to wave and run simulation.

![](https://github.com/micro-FPGA/riscv-contest-2018/blob/master/doc/images/libero_modelsim.png)

And you see how picorv32 is passing I-ADD-01 compliance test. 

Step by step:
* Get the project: [picorv32 project for Libero](https://github.com/micro-FPGA/picorv32/tree/master/boards/SMF2000/picorv32_test) 
* Open it in Libero
* Click Simulate (Modelsim opens)
* Click on system_0 in "sim" tab
* Drag DEBUG_LED from Objects to Wave
* Select Memory List
* Double click on tb/system_0/memory
* Right click in Memory Data, Import Data Patterns
* Change to "Verilog Hex", click on Browse select firmware.mem
* Change sim time from 100fs to 100us, click on run icon
* Click on zoom Full

Now it is time to decide what boot option you choose for your final design, the options are listed in [SoC Design](https://github.com/micro-FPGA/riscv-contest-2018/wiki/SoC-Design) Section.
