The OBUF primitive, also known as the Output Buffer, is a basic digital logic component that provides an output signal (O) from a given input signal (I). The OBUF's primary function is to buffer or isolate the output from the input, preventing any external influences on the internal workings of the subsequent circuitry.


This device is supported in Apicula.
## Ports

| Port | Size | Direction |
|------|------|-----------|
| I | 1 | input |
| O | 1 | output |


## Verilog Instantiation
```verilog
OBUF obuf_inst (
    .I(I),
    .O(O)
);
```
