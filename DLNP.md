The Gowin DLNP primitive functions as a latch with the ability to perform asynchronous preset, and it features an active-low control signal G.


This device is not yet supported in Apicula
## Ports

| Port | Size | Direction |
|------|------|-----------|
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
DLNP #(
    .INIT(INIT)
) dlnp_inst (
    .D(D),
    .G(G),
    .PRESET(PRESET),
    .Q(Q)
);
```
