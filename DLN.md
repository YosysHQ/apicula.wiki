The Gowin DLN primitive is a latch with the control signal active-low, meaning its input (G) is used in an inverted manner. This implies that the gate is normally high and becomes low to enable the latch, which stores data at inputs D. The output (Q) of this latch reflects the stored data.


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
