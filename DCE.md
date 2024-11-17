The DCE primitive allows the internal logic to dynamically enable or disable the GCLK network, reducing total device power when the clock is disabled. When enabled, it slew's all logic driven by this clock.


This device is not yet supported in Apicula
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
