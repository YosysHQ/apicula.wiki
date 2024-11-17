The D Flip-Flop (DFF) primitive, pos-edge triggered, is commonly used for signal sampling and processing. The port diagram shows inputs D, CLK, and output QDFF. Port descriptions indicate that D is an input data input, CLK is an input clock input, and Q is an output data output.


This device is supported in Apicula.
## Ports

| Port | Size | Direction |
|------|------|-----------|
| CLK | 1 | input |
| D | 1 | input |
| Q | 1 | output |


## Parameters

| Parameter | Default Value |
|-----------|---------------|
| INIT | 0 (0b0) |


## Verilog Instantiation
```verilog
DFF #(
    .INIT(INIT)
) dff_inst (
    .CLK(CLK),
    .D(D),
    .Q(Q)
);
```
