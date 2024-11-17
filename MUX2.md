The Gowin MUX2 primitive is a 2-to-1 multiplexer that selects one of two inputs as the output based on a selection signal, also referred to as the channel-selection signal or selection signal. The primitive has four ports: I0 and I1 for the input data, S0 for the selection signal, and O for the output data. Its truth table shows that when S0 is 0, I0 is transmitted to the output, and when S0 is 1, I1 is transmitted to the output. The primitive can be instantiated in a Verilog module using the specified syntax.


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
MUX2 mux2_inst (
    .I0(I0),
    .I1(I1),
    .O(O),
    .S0(S0)
);
```
