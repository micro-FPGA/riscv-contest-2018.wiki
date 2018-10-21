*Some notes for the category fastest design*

Only Dhrystones per Second metrics is used so the design must maximize CPI, computing performance and maximum clock rate it can run and it should run at that maximum clock on the selected target!

For Microsemi you could over-clock a lot when you run the board at -40C ambient. However the judges would unlikely be very happy if you write in your context entry documentation that the Dhrystone test must be done in climate chamber.

# Lattice UP5K
Hint: use the DSP blocks to the max


# Microsemi
For fastest design the code and data must be in FPGA RAM made of LSRAM blocks (all code+data fits into LSRAM), eNVM/eSRAM can not be used, all code most be copied from eNVM to local LSRAM.

RV32IM should be implemented not RV32I.