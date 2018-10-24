## SmartFusion/IGLOO2

### Cortex-M3 assisted boot
This boot method is only possible with SmartFusion2 based targets, here example SmartDesign canvas:

![assisted boot example](https://github.com/micro-FPGA/engine-V/blob/master/doc/images/assisted_boot.png)
 FIC is configured as APB3 and connected directly to Dual ported LSRAM port A. LSRAM Port B is exported from smartdesign.

Then in your toplevel you have verilog code:

```c
ev_boot ev_boot_0 (
    .CLK1_PAD (SYSCLK),   // Clock from External Pin
    .DEVRST_N (RESET_N),  // Reset from External Pin
     // LSRAM memory interface
    .B_WEN    (WEN),      // Write enable
    .B_DIN    (DIN),      // Data to LSRAM block
    .B_ADDR   (ADDR),     // Address to LSRAM block
    .B_DOUT   (DOUT),     // Data out from initialized RAM

    .cpu_clk  (CLK_OUT)   // Clock to SoftCPU from PLL
);
```

From here you can continue to write your verilog code. Of course Cortex-M3 must make make "memcopy" at startup to copy your RISCV Code from eNVM into your LSRAM Block.

Note: this is only as "example" - the DP RAM Generator does not generate byte enables, so the example only can write full write 32 bits.

For the SoC resource utilization there are extra 34 LUT involved, coming from the SmartDesign MSS Block.

## iCE40 Ultra Plus

