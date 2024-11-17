


This device is not yet supported in Apicula
## Ports

| Port | Size | Direction |
|------|------|-----------|
| F | 1 | output |
| I0 | 1 | input |
| I1 | 1 | input |
| I2 | 1 | input |
| I3 | 1 | input |
| I4 | 1 | input |
| I5 | 1 | input |
| I6 | 1 | input |
| I7 | 1 | input |


## Parameters

| Parameter | Default Value |
|-----------|---------------|
| INIT | 0 (0b0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000) |


## Verilog Instantiation
```verilog
LUT8 #(
    .INIT(INIT)
) lut8_inst (
    .F(F),
    .I0(I0),
    .I1(I1),
    .I2(I2),
    .I3(I3),
    .I4(I4),
    .I5(I5),
    .I6(I6),
    .I7(I7)
);
```
