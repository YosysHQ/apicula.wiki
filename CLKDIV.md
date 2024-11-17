# CLKDIV

## Ports

| Port | Size | Direction |
|------|------|-----------|
| CALIB | 1 | input |
| CLKOUT | 1 | output |
| HCLKIN | 1 | input |
| RESETN | 1 | input |


## Parameters

| Parameter | Default Value |
|-----------|---------------|
| DIV\_MODE | 2 |


## Verilog Instantiation
```verilog
CLKDIV #(
    .DIV_MODE(DIV_MODE)
) clkdiv_inst (
    .CALIB(CALIB),
    .CLKOUT(CLKOUT),
    .HCLKIN(HCLKIN),
    .RESETN(RESETN)
);
```
