The DLNPE (Data Latch with Asynchronous Preset, Latch Enable, and Inverted Gate) primitive is a latch that provides enable control and preset functionality. It has an active-low control signal G and an asynchronous preset input PRESET, which is active-high. The primitive also features a clock enable input CE, and its output Q provides the data output.


This device is not yet supported in Apicula
## Ports

| Port | Size | Direction |
|------|------|-----------|
| CE | 1 | input |
| D | 1 | input |
| G | 1 | input |
| PRESET | 1 | input |
| Q | 1 | output |


## Parameters

| Parameter | Default Value |
|-----------|---------------|
| INIT | 1 (0b1) |


## Verilog Instantiation
```verilog
DLNPE #(
    .INIT(INIT)
) dlnpe_inst (
    .CE(CE),
    .D(D),
    .G(G),
    .PRESET(PRESET),
    .Q(Q)
);
```
