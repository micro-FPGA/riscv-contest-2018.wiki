For Dhrystone files at the github location (from official rules)
https://github.com/riscv/riscv-tests/tree/master/benchmarks/dhrystone

should be used, there are 3 files:

1. dhrystone.c
2. dhrystone.h
3. dhrystone_main.c

Those files should be used without modifications. Hoewer there are more files needed to compile Dhrystone for riscv - we must assume that those other files should also be taken from the same riscv github repository.

Additional files used by Dhrystone

1. util.h - pulled in from dhrystone_main.c
2. sysutils.c

## Changes needed to sources
To get correct Dhrystone printout it is needed to redefine HZ, otherwise the printout would be meaningless. This can be done in util.h so the main 3 source files would remain untouched.

Please define it with LL at the to avoid negative Dhrystone numbers, like this:

```c
#undef HZ
#define HZ 50000000LL
```
You should define HZ equal to the the actual clock frequency your SoftCPU can run - on given platform!







