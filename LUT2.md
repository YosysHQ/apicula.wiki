The LUT2 primitive is a 2-input look-up table that allows you to look up corresponding data according to the input address after initializing, then it outputs the data.


This device is supported in Apicula.
## Ports

| Port | Size | Direction |
|------|------|-----------|
| F | 1 | output |
| I0 | 1 | input |
| I1 | 1 | input |


## Parameters

| Parameter | Default Value |
|-----------|---------------|
| INIT | 0 (0b0000) |


## Verilog Instantiation
```verilog
LUT2 #(
    .INIT(INIT)
) lut2_inst (
    .F(F),
    .I0(I0),
    .I1(I1)
);
```
