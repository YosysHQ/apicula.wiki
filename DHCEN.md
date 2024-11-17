# DHCEN

## Ports

| Port | Size | Direction |
|------|------|-----------|
| CE | 1 | input |
| CLKIN | 1 | input |
| CLKOUT | 1 | output |


## Verilog Instantiation
```verilog
DHCEN dhcen_inst (
    .CE(CE),
    .CLKIN(CLKIN),
    .CLKOUT(CLKOUT)
);
```
