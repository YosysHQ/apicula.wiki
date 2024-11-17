The MULT12X12 primitive implements a 12-bit multiplication, which can perform multiplications such as A * B or (A ± D) * B. It is one of two multiplier modes available in each DSP macro unit, with the other being the 27x36 multiplier.


This device is not yet supported in Apicula
## Ports

| Port | Size | Direction |
|------|------|-----------|
| A | 12 | input |
| B | 12 | input |
| CE | 2 | input |
| CLK | 2 | input |
| DOUT | 24 | output |
| RESET | 2 | input |


## Parameters

| Parameter | Default Value |
|-----------|---------------|
| AREG\_CE | CE0 |
| AREG\_CLK | BYPASS |
| AREG\_RESET | RESET0 |
| BREG\_CE | CE0 |
| BREG\_CLK | BYPASS |
| BREG\_RESET | RESET0 |
| MULT\_RESET\_MODE | SYNC |
| OREG\_CE | CE0 |
| OREG\_CLK | BYPASS |
| OREG\_RESET | RESET0 |
| PREG\_CE | CE0 |
| PREG\_CLK | BYPASS |
| PREG\_RESET | RESET0 |


## Verilog Instantiation
```verilog
MULT12X12 #(
    .AREG_CE(AREG_CE),
    .AREG_CLK(AREG_CLK),
    .AREG_RESET(AREG_RESET),
    .BREG_CE(BREG_CE),
    .BREG_CLK(BREG_CLK),
    .BREG_RESET(BREG_RESET),
    .MULT_RESET_MODE(MULT_RESET_MODE),
    .OREG_CE(OREG_CE),
    .OREG_CLK(OREG_CLK),
    .OREG_RESET(OREG_RESET),
    .PREG_CE(PREG_CE),
    .PREG_CLK(PREG_CLK),
    .PREG_RESET(PREG_RESET)
) mult12x12_inst (
    .A(A),
    .B(B),
    .CE(CE),
    .CLK(CLK),
    .DOUT(DOUT),
    .RESET(RESET)
);
```
