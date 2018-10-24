*Some notes for the category fastest design*

Only Dhrystones per Second metrics is used so the design must minimize CPI, computing performance and maximum clock rate it can run and it should run at that maximum clock on the selected target!

# Lattice UP5K
Hint: use the DSP blocks to the max, maybe it is possible to even implement RV32IM

You must use a bootstrap to load code over UART or from SPI into SPRAM, XiP from SPI is way too slow.


# Microsemi
For fastest design the code and data must be in FPGA RAM made of LSRAM blocks (all code+data fits into LSRAM), eNVM/eSRAM can not be used, all code most be copied from eNVM to local LSRAM, this can be done by a bootstrap, by some FSM or with Cortex-M3 assisted boot (in that case Cortex-M3 would copy code from eNVM into LSRAM block muxed to FIC port durint pre-boot of the RISCV CPU). 

RV32IM should be implemented not RV32I.

You could over-clock MicroSemi FPGA a lot when you run the board at -40C ambient. However the judges would unlikely be very happy if you write in your contest entry documentation that the Dhrystone test must be done in climate chamber.

