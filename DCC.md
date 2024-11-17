The HCLK duty cycle correction module (DCC) is a primitive that corrects the duty cycle of the input clock signal. The DCC has two ports: CLKIN, which receives the input clock signal, and CLKOUT, which outputs the corrected clock signal. The functionality of the Gowin DCC primitive is to take an input clock signal, possibly with an incorrect duty cycle, and output a clock signal with a standard 50% duty cycle.


This device is not yet supported in Apicula
## Ports

| Port | Size | Direction |
|------|------|-----------|
| CLKIN | 1 | input |
| CLKOUT | 1 | output |


## Parameters

| Parameter | Default Value |
|-----------|---------------|
| DCC\_EN | 1 (0b1) |


## Verilog Instantiation
```verilog
DCC #(
    .DCC_EN(DCC_EN)
) dcc_inst (
    .CLKIN(CLKIN),
    .CLKOUT(CLKOUT)
);
```
