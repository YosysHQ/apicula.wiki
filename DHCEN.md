The DHCEN primitive allows for dynamic control over the HCLK signal, enabling it to be turned on or off. It is conductive when the CE (Clock Enable) input is low, making it suitable for applications where clock enable functionality is required. The output of DHCEN can be connected to various clocks in different devices, such as IOLOGIC, CLKDIV, DQS, PLL/PLLVR/PLLO, DCC, DCCG, and CLKDIV2, to control the HCLK signal in those devices.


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
