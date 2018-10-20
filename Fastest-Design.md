Some notes for the category smallest design

Only Dhrystones per Second metrics is used so the design must maximize CPI, computing performance and maximum clock rate it can run and it should run at that maximum clock on the selected target!

# Lattice UP5K



# Microsemi
For fastest design the code and data must be in FPGA RAM made of LSRAM block, eNVM/eSRAM can not be used, all code most be copied from eNVM to local LSRAM.

RV32IM should be implemented not RV32I.