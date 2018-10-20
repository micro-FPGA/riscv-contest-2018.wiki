*Some notes for the category smallest design*

# Lattice UP5K
Minimal FPGA RAM use would be 1 EBR and 1 SPRAM



# Microsemi
Minimal FPGA RAM use would be 2 uSRAM 

eNVM and eSRAM would not count as FPGA RAM resources as they are not part of FPGA logic at least in SmartFusion2 where they are directly excluded from FPGA fabric resources. For IGLOO2 those resources are however counted as FPGA (or generic) resources.
