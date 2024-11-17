The Gowin DLCE (Data Latch with Asynchronous Clear and Latch Enable) primitive is a data latch that has the function of enable control and asynchronous clear, with the control signal G being active-high. This means that the latch can be enabled or disabled by the G signal, and when cleared, the output Q will be reset to its initial value.


This device is not yet supported in Apicula
## Ports

| Port | Size | Direction |
|------|------|-----------|
| CLEAR | 1 | input |
| D | 1 | input |
| G | 1 | input |
| GE | 1 | input |
| Q | 1 | output |


## Parameters

| Parameter | Default Value |
|-----------|---------------|
| INIT | 0 (0b0) |


## Verilog Instantiation
```verilog
DLCE #(
    .INIT(INIT)
) dlce_inst (
    .CLEAR(CLEAR),
    .D(D),
    .G(G),
    .GE(GE),
    .Q(Q)
);
```
