![](https://github.com/micro-FPGA/riscv-contest-2018/blob/master/doc/images/riscv-logo-1.png)
# Welcome to the wiki for RISC-V Contest 2018

## Smallest Lattice
| Design           | LUT    | DSP | EBR   | SPRAM | Boot          | TrapE |
|------------------|--------|-----|-------|-------|---------------|-------|
| brouhaha         | >220   | 0?  | ?     | ?     | ?             | No*   |
| spinalHDL        | 1610LC | 0   | 4     | 2     | SPI XiP       | No    |
| engine-V         | ~350   | 1?  | 6*    | 1     | SPI bootstrap | No    |


## Smallest Microsemi
| Design           | LE/FabLUT  | DSP | uSRAM/LSRAM | eSRAM/eNVM | Boot       | MHz   |
|------------------|------------|-----|-------------|------------|------------|-------|
| brouhaha         | <300 ?     | 0   |             |            | ?          |       |
| engine-V         | ~356/276   | 0   | 1/1         | +/+        | M3         | 50    |
| engine-V-opt     | ~430/?     | 0   | 1/2         | +/+        | M3         | 133   |
| engine-V-fast    | ~430/?     | 0   | 1/17        | 0/+        | M3         | 133   |

LE is Logic Elements FabLUT is actual number of LUT's used (excludes Interface LUT's)
  

## Fastest Lattice
| Design           | Dhrystone | DMIPS | CPU MHz | DMIPS/MHz | 
|------------------|-----------|-------|---------|-----------|
| spinalHDL        |           |       | 26      | 1.27       | 


## Fastest Microsemi
| Design           | Dhrystone | DMIPS | CPU MHz | DMIPS/MHz |  
|------------------|-----------|-------|---------|-----------|
| spinalHDL        |           |       | 114     | 1.3       |


  



