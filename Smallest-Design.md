*Some notes for the category smallest design*

# Lattice UP5K
Minimal FPGA RAM use would be 1 EBR and 1 SPRAM or only 1 SPRAM when booting from XiP SPI Flash



# Microsemi
Absolute minimal FPGA RAM use would be 2 uSRAM 

eNVM and eSRAM would not count as FPGA RAM resources as they are not part of FPGA logic at least in SmartFusion2 where they are directly excluded from FPGA fabric resources. For IGLOO2 those resources are however counted as FPGA (or generic) resources.

The scoring is not clear but most likely a design with smallest LE use and reasonable use of uSRAM/LSRAM would still win. Please note that in case eNVM/eSRAM are used you must also provide your verilog models for them under BSD/Apache license for verification with verilator. 
