# MUX4

## Ports

| Port | Size | Direction |
|------|------|-----------|
| I0 | 1 | input |
| I1 | 1 | input |
| I2 | 1 | input |
| I3 | 1 | input |
| O | 1 | output |
| S0 | 1 | input |
| S1 | 1 | input |


## Verilog Instantiation
```verilog
MUX4 mux4_inst (
    .I0(I0),
    .I1(I1),
    .I2(I2),
    .I3(I3),
    .O(O),
    .S0(S0),
    .S1(S1)
);
```
