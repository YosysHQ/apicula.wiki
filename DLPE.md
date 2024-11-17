The DLPE (Data Latch with Asynchronous Preset and Latch Enable) primitive is a latch that provides enable control and preset functions, with the control signal G being active-high. The input ports include D (data), PRESET (asynchronous preset, active-high), G (control signal, active-high), CE (clock enable), and the output port Q (data output).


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
