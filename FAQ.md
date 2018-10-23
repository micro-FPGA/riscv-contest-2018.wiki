Q: Is there an official FAQ?

A: No

Q: What formula is used to calculate "total used resources" score?

A: Very likely the resource utilization single number metrics is not calculated by a formula. If such formula would exist but is not being published with the contest rules it would be very unfair. It is to be assumed that there is some sort of common sense applied when comparing the resource utilization.

Q: Is per resource utilization percentage being used to in the "total resource used" metrics?

A: There is no feasible way to include the percentage of use, say if the design uses eSRAM on Microsemi it would always use 100% of that type of resource, if that 100% would be used as "100% utilized" then the usage of other resources would not be counted. Again it is to be assumed that common sense is applied here. Say if some design uses all available block RAM's to replace LUT logic and reduce the logic utilization metrics, then this type of RAM over-utilization could have negative impact on the design utilization scoring. If you use one BRAM to replace state machine, then that would not earn you any utilization penalty.

Q: How are RV32I compliance test suite results verified?

A: There are 55 tests defined, they all must pass and they all must produce correct signature. As riscv official documents to not define the verification using other means as by signature check, we must provide designs that can be used to run the tests and to produce those signatures for the judges to verify. If we want to qualify in full then we must provide the signature creation capabilities both on verilator testbench as on real hardware running on defined platforms we are targeting.

Q: Are registers pushed into IOB counted?

A: No, the rules say that only fabric LE are counted, if your design pushes the final flip flop into the FF inside the IO Pad then you save one LE possible on total LE count. But also here it makes sense to have sense and not use all unused IO registers to save a few LE in total utilization.

Q: Microsemi Fabric memories are not initialized, would LUTROM based bootrom count in LE utilization?

A: Yes. You should count that the logic utilization report from Libero is taken "AS IS" and the bootrom LE's will not be excluded.

Q: Is obfuscated verilog accepted?

A: No, as in that case it would not be possible to verify that the sources comply to the licensing terms.


