


This device is not yet supported in Apicula
## Ports

| Port | Size | Direction |
|------|------|-----------|
| I0 | 1 | input |
| I1 | 1 | input |
| O | 1 | output |
| S0 | 1 | input |


## Verilog Instantiation
```verilog
MUX2_MUX16 mux2_mux16_inst (
    .I0(I0),
    .I1(I1),
    .O(O),
    .S0(S0)
);
```
