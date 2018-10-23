This guide is for Windows (it should be simpler on Linux), it is do it all from scratch type of tutorial.

Step 1: Installation
* Download/Install Libero
* Get Silver License select node locked
* Download/Install Radiant
* Request free License select node locked
* Download [riscv-none-embedded](https://gnu-mcu-eclipse.github.io/toolchain/riscv/) 
* Download the [very old windows binary version of verilator](https://www.veripool.org/boards/1/topics/945-Verilator-Verilator-binaries-for-windows)
* Download/install MSVC 2003 express (to compile verilated files)
* Git: https://github.com/riscv/riscv-tests
* Git: https://github.com/riscv/riscv-compliance
* Git: https://github.com/zephyrproject-rtos/zephyr/tree/zephyr-v1.13.0

Step 2: Testing verilator
* Git: https://github.com/cliffordwolf/picorv32
* Goto \scripts\csmith folder
* run verilator there
* Start MSVC, create project, add verilated files
* Fix the incremental linking issue
* Compile to EXE, this is the simulator now!
* put a file named "test.hex" in VERILOG hex format in the same folder as the EXE file
* Run the EXE to simulate the picorv32

this verifies that your setup is working and can be used for the "verilator" requirements.

note: GCC can convert elf files to required format, there is no need for special conversion tools.

Next steps setup your compile environment to build all binary RISCV applications that are needed by the rules.

Step 3: Compiling the RV32I Compliance files
* goto \riscv-compliance\riscv-test-suite\rv32i
* make sure you have **make** working OR setup simple COMPILE.BAT 
* goto \riscv-compliance\riscv-test-env
* create a new folder
* copy from "p" folder all files
* fix linker script
* fix riscv_test.h
* goto \riscv-compliance\riscv-target
* create new folder
* copy some files to here
* do something with them
* goto \riscv-compliance\riscv-test-suite\rv32i
* type **make** or start your COMPILE.BAT

You should get now 55 binaries for the compliance test!

Step 4: Compiling Drhystone

TODO

Step 5: Compiling Zephyr
* goto \zephyr\drivers\serial
* copy/create Kconfig.yourcpu and uart_yourcpu.c files
* do something with them
* add your driver to CMakeLists.txt and Kconfig
* goto \zephyr\arch\riscv32\soc\riscv-privilege
* create yoursoc folder 
* copy some files there
* do something with them
* goto \zephyr\boards\riscv32
* create yourboard folder copy some file there
* do something with them
* goto samples\hello_world
* setup some env variables
* type **cmake -Gninja**
* type **ninja menuconfig**
* select your soc, uart driver, disable PLIC and some more stuff
* type **ninja**
* get the binary from \build\zephyr

You may have to twiddle a little to get the ninja working

Step 5: Compiling Bootloader(s)

Skip this step if you plan to use bootable XiP (linear SPI Flash IP needed) for both Microsemi and Lattice.

TODO

Step 6: Simulation of the SoftCPU




















