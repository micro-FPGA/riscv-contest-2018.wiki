**Must pass RV32I compliance tests**

There are 55 tests total and 55 reference outputs from those tests. To pass the compliance 55 signatures should be generated and compared to the reference outputs.

It is not clear from the rules to what ISA specification documents the SoftCPU should comply - to be assumed that the latest ones, those being 2.2 for user level ISA a 1.10 for privileged spec.

The compliance tests do not test all compliance required by RV32I user level specification document, they test however some features described in the privileged architecture document.