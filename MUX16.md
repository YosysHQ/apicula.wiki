


This device is not yet supported in Apicula
## Ports

| Port | Size | Direction |
|------|------|-----------|
| I0 | 1 | input |
| I1 | 1 | input |
| I10 | 1 | input |
| I11 | 1 | input |
| I12 | 1 | input |
| I13 | 1 | input |
| I14 | 1 | input |
| I15 | 1 | input |
| I2 | 1 | input |
| I3 | 1 | input |
| I4 | 1 | input |
| I5 | 1 | input |
| I6 | 1 | input |
| I7 | 1 | input |
| I8 | 1 | input |
| I9 | 1 | input |
| O | 1 | output |
| S0 | 1 | input |
| S1 | 1 | input |
| S2 | 1 | input |
| S3 | 1 | input |


## Verilog Instantiation
```verilog
MUX16 mux16_inst (
    .I0(I0),
    .I1(I1),
    .I10(I10),
    .I11(I11),
    .I12(I12),
    .I13(I13),
    .I14(I14),
    .I15(I15),
    .I2(I2),
    .I3(I3),
    .I4(I4),
    .I5(I5),
    .I6(I6),
    .I7(I7),
    .I8(I8),
    .I9(I9),
    .O(O),
    .S0(S0),
    .S1(S1),
    .S2(S2),
    .S3(S3)
);
```
