The DLNC primitive is a latch with asynchronous clear capability. It takes in an input data signal D, a gate signal G that is active-low, and a clear signal CLEAR. The output QCLEAR is affected by the CLEAR signal when it is asserted asynchronously, regardless of the state of the D and G signals.


This device is not yet supported in Apicula
## Ports

| Port | Size | Direction |
|------|------|-----------|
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
DLNC #(
    .INIT(INIT)
) dlnc_inst (
    .CLEAR(CLEAR),
    .D(D),
    .G(G),
    .Q(Q)
);
```
