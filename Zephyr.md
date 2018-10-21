Requirements: 
1. must use 1.13 version without modification to the OS Core
2. must be able to boot Philosophers and Synchronization
3. must a run "the provided" zephyr application

Notes: 
1. It is not so clear what is considered OS Core
2. It should be acceptable that Philosophers and Synchronization boot only in verilator
3. It should be acceptable to provide "LED Blinky" or "Hello World" to run on real hardware
4. PLIC support is not required can be disabled, then machine timer interrupt would be used

## Implementation
All required applications run easily within 32K shared CODE/DATA memory. SoC requirements for Zephyr are explained in SoC design wiki page

## Drivers

### Timer
Timer Driver should be enabled in
```
-> Device Drivers -> RISCV Machine Timer
[*] RISCV Machine Timer
```

### Interrupt
PLIC Driver can be disabled in

```
-> Device Drivers -> Interrupt Controller
[ ] Platform Level Interrupt Controller (PLIC)
```

### Console

