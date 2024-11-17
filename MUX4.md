The Gowin MUX4 primitive is a 4-to-1 multiplexer that selects one of four inputs as the output based on the selection signal. It has two selection inputs (S0 and S1) and four data input signals (I0, I1, I2, and I3). The port diagram and description are provided in Figure 3-7 and Table 3-18, respectively.


This device is not yet supported in Apicula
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
