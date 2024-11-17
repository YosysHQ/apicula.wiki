LUT3 is a 3-input look-up table. After initializing, you can look up the corresponding data according to the input address, then it outputs the data.


This device is supported in Apicula.
## Ports

| Port | Size | Direction |
|------|------|-----------|
| F | 1 | output |
| I0 | 1 | input |
| I1 | 1 | input |
| I2 | 1 | input |


## Parameters

| Parameter | Default Value |
|-----------|---------------|
| INIT | 0 (0b00000000) |


## Verilog Instantiation
```verilog
LUT3 #(
    .INIT(INIT)
) lut3_inst (
    .F(F),
    .I0(I0),
    .I1(I1),
    .I2(I2)
);
```
