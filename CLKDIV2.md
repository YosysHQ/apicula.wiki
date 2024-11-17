The CLKDIV2 is a clock divider that generates a divide-by-two clock with the same phase as the input clock. It can drive several other modules, including FCLK of IOLOGIC, CLKIN and CLKFB of PLL, FCLK of DQS, HCLKIN of CLKDIV, and DDRDLL of CLKIN.


This device is supported in Apicula.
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
