# CLKDIVG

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
