It is possible to use vendor neutral verilog for initial testing - compliance tests are pretty small they would fit into LUT ROM.

For Dhrystone or Zephyr some RAM init or XiP solution must be choosen. When using UART Bootloader or XiP from SPI Flash all code can remain vendor neutral. All other options involve the use of the hard IP Blocks in SmartFusion2/IGLOO2.