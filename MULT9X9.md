The MULT9X9 is a multiplier unit that supports 9-bit multiplication, allowing for the implementation of the equation: DOUT = A × B.


This device is supported in Apicula.
## Ports

| Port | Size | Direction |
|------|------|-----------|
| A | 9 | input |
| ASEL | 1 | input |
| ASIGN | 1 | input |
| B | 9 | input |
| BSEL | 1 | input |
| BSIGN | 1 | input |
| CE | 1 | input |
| CLK | 1 | input |
| DOUT | 18 | output |
| RESET | 1 | input |
| SIA | 9 | input |
| SIB | 9 | input |
| SOA | 9 | output |
| SOB | 9 | output |


## Parameters

| Parameter | Default Value |
|-----------|---------------|
| AREG | 0 (0b0) |
| ASIGN\_REG | 0 (0b0) |
| BREG | 0 (0b0) |
| BSIGN\_REG | 0 (0b0) |
| MULT\_RESET\_MODE | SYNC |
| OUT\_REG | 0 (0b0) |
| PIPE\_REG | 0 (0b0) |
| SOA\_REG | 0 (0b0) |


## Verilog Instantiation
```verilog
MULT9X9 #(
    .AREG(AREG),
    .ASIGN_REG(ASIGN_REG),
    .BREG(BREG),
    .BSIGN_REG(BSIGN_REG),
    .MULT_RESET_MODE(MULT_RESET_MODE),
    .OUT_REG(OUT_REG),
    .PIPE_REG(PIPE_REG),
    .SOA_REG(SOA_REG)
) mult9x9_inst (
    .A(A),
    .ASEL(ASEL),
    .ASIGN(ASIGN),
    .B(B),
    .BSEL(BSEL),
    .BSIGN(BSIGN),
    .CE(CE),
    .CLK(CLK),
    .DOUT(DOUT),
    .RESET(RESET),
    .SIA(SIA),
    .SIB(SIB),
    .SOA(SOA),
    .SOB(SOB)
);
```
