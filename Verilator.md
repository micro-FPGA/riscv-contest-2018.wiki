
# Verilator on Windows

The old binaries can be used, either MSVC Express or Mingw can be used to compile the verilated code

## Compiling with MSVC

![](https://github.com/micro-FPGA/riscv-contest-2018/blob/master/doc/images/verilator_mscv.png)

## Compiling with MINGW

```c
set VERI=C:\riscv\verilator-3.841
set INC=%VERI%\include
gcc -I .\obj_dir -I %INC%  %INC%\verilated.cpp .\obj_dir\Vtestbench.cpp .\obj_dir\Vtestbench__Syms.cpp testbench.cc -lstdc++
```
The important switch is the -lstdc++

