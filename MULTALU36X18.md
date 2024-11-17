The MULTALU36X18 primitive is a 36x18 multiplier with ALU (Arithmetic Logic Unit) function, supporting three arithmetic modes: 
- A signed multiplication mode where C=A*B
- An unsigned addition mode where DOUT = A + B
- A signed addition mode where DOUT = A + B when A and B are both positive or both negative.


This device is supported in Apicula.
## Ports

| Port | Size | Direction |
|------|------|-----------|
| A | 18 | input |
| ACCLOAD | 1 | input |
| ASIGN | 1 | input |
| B | 36 | input |
| BSIGN | 1 | input |
| C | 54 | input |
| CASI | 55 | input |
| CASO | 55 | output |
| CE | 1 | input |
| CLK | 1 | input |
| DOUT | 54 | output |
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
| CREG | 0 (0b0) |
| C\_ADD\_SUB | 0 (0b0) |
| MULTALU36X18\_MODE | 0 (0b00000000000000000000000000000000) |
| MULT\_RESET\_MODE | SYNC |
| OUT\_REG | 0 (0b0) |
| PIPE\_REG | 0 (0b0) |


## Verilog Instantiation
```verilog
MULTALU36X18 #(
    .ACCLOAD_REG0(ACCLOAD_REG0),
    .ACCLOAD_REG1(ACCLOAD_REG1),
    .AREG(AREG),
    .ASIGN_REG(ASIGN_REG),
    .BREG(BREG),
    .BSIGN_REG(BSIGN_REG),
    .CREG(CREG),
    .C_ADD_SUB(C_ADD_SUB),
    .MULTALU36X18_MODE(MULTALU36X18_MODE),
    .MULT_RESET_MODE(MULT_RESET_MODE),
    .OUT_REG(OUT_REG),
    .PIPE_REG(PIPE_REG)
) multalu36x18_inst (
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
    .DOUT(DOUT),
    .RESET(RESET)
);
```
