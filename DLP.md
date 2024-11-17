The DLP (Data Latch with Asynchronous Preset) primitive is a latch that can be preset asynchronously by an active-high control signal. It has four ports: D (data input), PRESET (asynchronous preset input, active-high), G (control signal, active-high), and Q (output data). The primitive can store the initial value of '1' unless the PRESET signal is asserted, at which point it stores the value on the D input.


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
