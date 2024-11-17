The DLPE (Data Latch with Asynchronous Preset and Latch Enable) primitive is a latch that provides enable control and preset functions. It has an active-high control signal G, which enables or disables the latch. The DLPE also features an asynchronous preset function, where a high signal on the PRESET input can set the output Q to its initial value, regardless of the state of the D input.


This device is not yet supported in Apicula
## Ports

| Port | Size | Direction |
|------|------|-----------|
| D | 1 | input |
| G | 1 | input |
| GE | 1 | input |
| PRESET | 1 | input |
| Q | 1 | output |


## Parameters

| Parameter | Default Value |
|-----------|---------------|
| INIT | 1 (0b1) |


## Verilog Instantiation
```verilog
DLPE #(
    .INIT(INIT)
) dlpe_inst (
    .D(D),
    .G(G),
    .GE(GE),
    .PRESET(PRESET),
    .Q(Q)
);
```
