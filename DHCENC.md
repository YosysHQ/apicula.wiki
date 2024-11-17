# DHCENC

## Ports

| Port | Size | Direction |
|------|------|-----------|
| CE | 1 | input |
| CLKIN | 1 | input |
| CLKOUT | 1 | output |
| CLKOUTN | 1 | output |


## Verilog Instantiation
```verilog
DHCENC dhcenc_inst (
    .CE(CE),
    .CLKIN(CLKIN),
    .CLKOUT(CLKOUT),
    .CLKOUTN(CLKOUTN)
);
```
