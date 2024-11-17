The DLNCE (Data Latch with Asynchronous Clear, Latch Enable, and Inverted Gate) primitive is a latch that can be controlled by an enable signal and cleared asynchronously. It has four ports: D (data input), Q (output data), CLEAR (asynchronous clear, active-high), G (control signal, active-low), and CE (clock enable). The primitive can store the value of the D input and output it on Q when enabled by CE, but will be cleared to its initial value (0) when the CLEAR signal is asserted.


This device is not yet supported in Apicula
## Ports

| Port | Size | Direction |
|------|------|-----------|
| CE | 1 | input |
| CLEAR | 1 | input |
| D | 1 | input |
| G | 1 | input |
| Q | 1 | output |


## Parameters

| Parameter | Default Value |
|-----------|---------------|
| INIT | 0 (0b0) |


## Verilog Instantiation
```verilog
DLNCE #(
    .INIT(INIT)
) dlnce_inst (
    .CE(CE),
    .CLEAR(CLEAR),
    .D(D),
    .G(G),
    .Q(Q)
);
```
