The Gowin DHCE primitive allows for dynamically turning on/off the HCLK signal, enabling or disabling the clock output. The primitive can be instantiated directly, as shown in the provided code examples. Its ports include CLKIN (clock input), CEN (clock enable input, active-low), and CLKOUT (clock output).


This device is not yet supported in Apicula
## Ports

| Port | Size | Direction |
|------|------|-----------|
| CEN | 1 | input |
| CLKIN | 1 | input |
| CLKOUT | 1 | output |


## Verilog Instantiation
```verilog
DHCE dhce_inst (
    .CEN(CEN),
    .CLKIN(CLKIN),
    .CLKOUT(CLKOUT)
);
```
