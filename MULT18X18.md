The Gowin MULT18X18 primitive supports 18-bit multiplication, taking two 18-bit inputs A and B, and producing a 36-bit output. It has multiple control ports for data selection, enable, clocking, and reset, indicating its potential to be used in more complex digital signal processing applications.


This device is not yet supported in Apicula
## Ports

| Port | Size | Direction |
|------|------|-----------|
| A | 18 | input |
| ASEL | 1 | input |
| ASIGN | 1 | input |
| B | 18 | input |
| BSEL | 1 | input |
| BSIGN | 1 | input |
| CE | 1 | input |
| CLK | 1 | input |
| DOUT | 36 | output |
| RESET | 1 | input |
| SIA | 18 | input |
| SIB | 18 | input |
| SOA | 18 | output |
| SOB | 18 | output |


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
MULT18X18 #(
    .AREG(AREG),
    .ASIGN_REG(ASIGN_REG),
    .BREG(BREG),
    .BSIGN_REG(BSIGN_REG),
    .MULT_RESET_MODE(MULT_RESET_MODE),
    .OUT_REG(OUT_REG),
    .PIPE_REG(PIPE_REG),
    .SOA_REG(SOA_REG)
) mult18x18_inst (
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
