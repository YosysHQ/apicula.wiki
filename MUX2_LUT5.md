


This device is supported in Apicula.
## Ports

| Port | Size | Direction |
|------|------|-----------|
| I0 | 1 | input |
| I1 | 1 | input |
| O | 1 | output |
| S0 | 1 | input |


## Verilog Instantiation
```verilog
MUX2_LUT5 mux2_lut5_inst (
    .I0(I0),
    .I1(I1),
    .O(O),
    .S0(S0)
);
```
