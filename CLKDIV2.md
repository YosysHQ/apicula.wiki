# CLKDIV2

## Ports

| Port | Size | Direction |
|------|------|-----------|
| CLKOUT | 1 | output |
| HCLKIN | 1 | input |
| RESETN | 1 | input |


## Verilog Instantiation
```verilog
CLKDIV2 clkdiv2_inst (
    .CLKOUT(CLKOUT),
    .HCLKIN(HCLKIN),
    .RESETN(RESETN)
);
```
