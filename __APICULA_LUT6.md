


This device is not yet supported in Apicula
## Ports

| Port | Size | Direction |
|------|------|-----------|
| F | 1 | output |
| I0 | 1 | input |
| I1 | 1 | input |
| I2 | 1 | input |
| I3 | 1 | input |
| M0 | 1 | input |
| M1 | 1 | input |


## Verilog Instantiation
```verilog
__APICULA_LUT6 __apicula_lut6_inst (
    .F(F),
    .I0(I0),
    .I1(I1),
    .I2(I2),
    .I3(I3),
    .M0(M0),
    .M1(M1)
);
```
