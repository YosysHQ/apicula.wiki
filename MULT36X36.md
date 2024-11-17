The MULT36X36 primitive supports 36-bit multiplication, as indicated by its name. It takes two 36-bit inputs A and B, along with some control signals such as clock (CLK), enable (CE), and reset (RESET). The output is a 72-bit result, denoted as MOUT[71:0]. There are also input signals ASIGN and BSIGN, which likely indicate the sign of each input number. The primitive's logic diagram shows several registers (REGA, REGB, REGP, and REGOUT0) and some internal logic to perform the multiplication operation.


This device is supported in Apicula.
## Ports

| Port | Size | Direction |
|------|------|-----------|
| A | 36 | input |
| ASIGN | 1 | input |
| B | 36 | input |
| BSIGN | 1 | input |
| CE | 1 | input |
| CLK | 1 | input |
| DOUT | 72 | output |
| RESET | 1 | input |


## Parameters

| Parameter | Default Value |
|-----------|---------------|
| AREG | 0 (0b0) |
| ASIGN\_REG | 0 (0b0) |
| BREG | 0 (0b0) |
| BSIGN\_REG | 0 (0b0) |
| MULT\_RESET\_MODE | SYNC |
| OUT0\_REG | 0 (0b0) |
| OUT1\_REG | 0 (0b0) |
| PIPE\_REG | 0 (0b0) |


## Verilog Instantiation
```verilog
MULT36X36 #(
    .AREG(AREG),
    .ASIGN_REG(ASIGN_REG),
    .BREG(BREG),
    .BSIGN_REG(BSIGN_REG),
    .MULT_RESET_MODE(MULT_RESET_MODE),
    .OUT0_REG(OUT0_REG),
    .OUT1_REG(OUT1_REG),
    .PIPE_REG(PIPE_REG)
) mult36x36_inst (
    .A(A),
    .ASIGN(ASIGN),
    .B(B),
    .BSIGN(BSIGN),
    .CE(CE),
    .CLK(CLK),
    .DOUT(DOUT),
    .RESET(RESET)
);
```
