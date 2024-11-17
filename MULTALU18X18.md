The MULTALU18X18 primitive is a 36x18 multiplier with ALU function that supports three arithmetic modes: addition, subtraction, and multiply. The operation performed by the primitive can be selected from these three options based on the values of the C\_ADD\_SUB input.


This device is supported in Apicula.
## Ports

| Port | Size | Direction |
|------|------|-----------|
| A | 18 | input |
| ACCLOAD | 1 | input |
| ASIGN | 1 | input |
| B | 18 | input |
| BSIGN | 1 | input |
| C | 54 | input |
| CASI | 55 | input |
| CASO | 55 | output |
| CE | 1 | input |
| CLK | 1 | input |
| D | 54 | input |
| DOUT | 54 | output |
| DSIGN | 1 | input |
| RESET | 1 | input |


## Parameters

| Parameter | Default Value |
|-----------|---------------|
| ACCLOAD\_REG0 | 0 (0b0) |
| ACCLOAD\_REG1 | 0 (0b0) |
| AREG | 0 (0b0) |
| ASIGN\_REG | 0 (0b0) |
| BREG | 0 (0b0) |
| BSIGN\_REG | 0 (0b0) |
| B\_ADD\_SUB | 0 (0b0) |
| CREG | 0 (0b0) |
| C\_ADD\_SUB | 0 (0b0) |
| DREG | 0 (0b0) |
| DSIGN\_REG | 0 (0b0) |
| MULTALU18X18\_MODE | 0 (0b00000000000000000000000000000000) |
| MULT\_RESET\_MODE | SYNC |
| OUT\_REG | 0 (0b0) |
| PIPE\_REG | 0 (0b0) |


## Verilog Instantiation
```verilog
MULTALU18X18 #(
    .ACCLOAD_REG0(ACCLOAD_REG0),
    .ACCLOAD_REG1(ACCLOAD_REG1),
    .AREG(AREG),
    .ASIGN_REG(ASIGN_REG),
    .BREG(BREG),
    .BSIGN_REG(BSIGN_REG),
    .B_ADD_SUB(B_ADD_SUB),
    .CREG(CREG),
    .C_ADD_SUB(C_ADD_SUB),
    .DREG(DREG),
    .DSIGN_REG(DSIGN_REG),
    .MULTALU18X18_MODE(MULTALU18X18_MODE),
    .MULT_RESET_MODE(MULT_RESET_MODE),
    .OUT_REG(OUT_REG),
    .PIPE_REG(PIPE_REG)
) multalu18x18_inst (
    .A(A),
    .ACCLOAD(ACCLOAD),
    .ASIGN(ASIGN),
    .B(B),
    .BSIGN(BSIGN),
    .C(C),
    .CASI(CASI),
    .CASO(CASO),
    .CE(CE),
    .CLK(CLK),
    .D(D),
    .DOUT(DOUT),
    .DSIGN(DSIGN),
    .RESET(RESET)
);
```
