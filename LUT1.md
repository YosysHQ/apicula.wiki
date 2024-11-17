The LUT1 primitive is a 1-input look-up table, used as a buffer and an inverter. After initialization, it can be looked up according to the input address, then outputting the corresponding data. It has one input (I0) and one output (F), with the initial value of LUT1 being set from 2'h0 to 2'h3 by default, as specified by the INIT parameter.


This device is supported in Apicula.
## Ports

| Port | Size | Direction |
|------|------|-----------|
| F | 1 | output |
| I0 | 1 | input |


## Parameters

| Parameter | Default Value |
|-----------|---------------|
| INIT | 0 (0b00) |


## Verilog Instantiation
```verilog
LUT1 #(
    .INIT(INIT)
) lut1_inst (
    .F(F),
    .I0(I0)
);
```
