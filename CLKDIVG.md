The CLKDIVG primitive is a clock divider module that generates a divider clock with the same phase as the input clock, similar in function to the CLKDIV. It has a fixed position and its input is from a fixed IO.


This device is not yet supported in Apicula
## Ports

| Port | Size | Direction |
|------|------|-----------|
| CALIB | 1 | input |
| CLKIN | 1 | input |
| CLKOUT | 1 | output |
| RESETN | 1 | input |


## Parameters

| Parameter | Default Value |
|-----------|---------------|
| DIV\_MODE | 2 |
| GSREN | false |


## Verilog Instantiation
```verilog
CLKDIVG #(
    .DIV_MODE(DIV_MODE),
    .GSREN(GSREN)
) clkdivg_inst (
    .CALIB(CALIB),
    .CLKIN(CLKIN),
    .CLKOUT(CLKOUT),
    .RESETN(RESETN)
);
```
