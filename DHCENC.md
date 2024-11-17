The DHCENC primitive, also known as Dynamic HCLK Enable, allows for dynamic control of the HCLK signal. It can be enabled or disabled based on the CE (Clock Enable) input, which is active-low. When CE is low, DHCENC conducts and enables the HCLK signal. The primitive has four ports: CLKIN (clock input), CE (clock enable), CLKOUT (clock output), and CLKOUTN (negated clock output).


This device is not yet supported in Apicula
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
