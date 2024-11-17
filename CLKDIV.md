The Gowin CLKDIV primitive generates a divider clock that has the same phase as the input clock, used in IO logic mode. It supports frequency division by 2/3.5/4/5/8 for certain devices (GW1N-1S, GW1NS-4, etc.) and by 2/3.5/4/5 for other devices (various Gowin models). The CALIB input signal can be used to adjust the output clock's phase in conjunction with the IOLOGIC primitive, with different adjustments made every falling edge depending on the division factor.


This device is supported in Apicula.
## Ports

| Port | Size | Direction |
|------|------|-----------|
| CALIB | 1 | input |
| CLKOUT | 1 | output |
| HCLKIN | 1 | input |
| RESETN | 1 | input |


## Parameters

| Parameter | Default Value |
|-----------|---------------|
| DIV\_MODE | 2 |


## Verilog Instantiation
```verilog
CLKDIV #(
    .DIV_MODE(DIV_MODE)
) clkdiv_inst (
    .CALIB(CALIB),
    .CLKOUT(CLKOUT),
    .HCLKIN(HCLKIN),
    .RESETN(RESETN)
);
```
