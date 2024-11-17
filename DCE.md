# DCE

## Ports

| Port | Size | Direction |
|------|------|-----------|
| CE | 1 | input |
| CLKIN | 1 | input |
| CLKOUT | 1 | output |


## Verilog Instantiation
```verilog
DCE dce_inst (
    .CE(CE),
    .CLKIN(CLKIN),
    .CLKOUT(CLKOUT)
);
```
