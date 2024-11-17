# DCCG

## Ports

| Port | Size | Direction |
|------|------|-----------|
| CLKIN | 1 | input |
| CLKOUT | 1 | output |


## Parameters

| Parameter | Default Value |
|-----------|---------------|
| DCC\_MODE | 0 (0b00) |


## Verilog Instantiation
```verilog
DCCG #(
    .DCC_MODE(DCC_MODE)
) dccg_inst (
    .CLKIN(CLKIN),
    .CLKOUT(CLKOUT)
);
```
