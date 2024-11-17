The Data Latch with Asynchronous Preset (DLP) is a latch that can be preset asynchronously, meaning its output (Q) can be set to the value of the data input (D) immediately, without waiting for a clock signal. This is achieved through the active-high control signal G and the asynchronous preset input (PRESET). The DLP primitive has four ports: D (data), PRESET (asynchronous preset), G (control signal), and Q (output data).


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
DLP #(
    .INIT(INIT)
) dlp_inst (
    .D(D),
    .G(G),
    .PRESET(PRESET),
    .Q(Q)
);
```
