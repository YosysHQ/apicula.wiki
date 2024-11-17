# DCC

## Ports

| Port | Size | Direction |
|------|------|-----------|
| CLKIN | 1 | input |
| CLKOUT | 1 | output |


## Parameters

| Parameter | Default Value |
|-----------|---------------|
| DCC\_EN | 1 (0b1) |


## Verilog Instantiation
```verilog
DCC #(
    .DCC_EN(DCC_EN)
) dcc_inst (
    .CLKIN(CLKIN),
    .CLKOUT(CLKOUT)
);
```
