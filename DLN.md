The DLN (Data Latch with Inverted Gate) primitive is a latch with the control signal active-low, meaning that its input G must be driven low to enable data to be latched. The port diagram shows that D represents the data input, Q represents the output of the latch, and G represents the inverted gate input.


This device is not yet supported in Apicula
## Ports

| Port | Size | Direction |
|------|------|-----------|
| D | 1 | input |
| G | 1 | input |
| Q | 1 | output |


## Parameters

| Parameter | Default Value |
|-----------|---------------|
| INIT | 0 (0b0) |


## Verilog Instantiation
```verilog
DLN #(
    .INIT(INIT)
) dln_inst (
    .D(D),
    .G(G),
    .Q(Q)
);
```
