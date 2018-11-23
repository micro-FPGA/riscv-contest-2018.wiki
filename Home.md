![](https://github.com/micro-FPGA/riscv-contest-2018/blob/master/doc/images/riscv-logo-1.png)
# Welcome to the wiki for RISC-V Contest 2018

## Smallest Lattice
| Design           | LUT/FabLUT   | DSP | EBR   | SPRAM | Boot          | MHz |
|------------------|--------------|-----|-------|-------|---------------|-----|
| spinalHDL        | 1610LC       | 0   | 4     | 2     | SPI XiP       |     |
| engine-V         | 330/280      | 0   | 4     | 1     | SPI bootstrap | 27  |


## Smallest Microsemi
| Design           | LE/FabLUT  | DSP | SRAM u/L/e  | eNVM | Boot       | MHz   |
|------------------|------------|-----|-------------|------|------------|-------|
| engine-V         | ~342/265   | 0   | 0.5/0.5/0.4 | +    | M3         | 50    |
| engine-V-opt     | ~430/?     | 0   | 0.5/2/0.4   | +    | M3         | 133?  |
| engine-V-fast    | ~430/?     | 0   | 0.5/17/0    | +    | M3         | 150?  |

LE is Logic Elements FabLUT is actual number of LUT's used (excludes Interface LUT's)
  

## Fastest Lattice
| Design           | Dhrystone | DMIPS | CPU MHz | DMIPS/MHz | 
|------------------|-----------|-------|---------|-----------|
| spinalHDL        |           |       | 26      | 1.27       | 


## Fastest Microsemi
| Design           | Dhrystone | DMIPS | CPU MHz | DMIPS/MHz |  
|------------------|-----------|-------|---------|-----------|
| spinalHDL        |           |       | 114     | 1.3       |


  



