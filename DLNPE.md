The DLNPE primitive is a latch with enable control and preset, where G is an active-low control signal. It has inputs for data (D), asynchronous preset (PRESET), clock enable (CE), and an inverted gate (G) that is not further described in the provided text. The output of the primitive is Q, which represents the data output.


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
