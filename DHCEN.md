The DHCEN primitive is used to dynamically turn on/off the clock signal HCLK, and it is conductive when CE (Clock Enable) is low. This means that when CE is high, the output of DHCEN is disabled, effectively turning off the clock signal HCLK, and when CE is low, the output of DHCEN enables the clock signal HCLK.


This device is supported in Apicula.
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
