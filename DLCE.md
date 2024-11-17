The DLCE (Data Latch with Asynchronous Clear and Latch Enable) primitive is a latch that has the function of enable control and asynchronous clear. The control signal G is active-high, indicating that it must be high to activate the latch. This means that data can only be latched when the G signal is high, and the CLEAR signal is used for an asynchronous reset, where clearing the latch overrides any other operation.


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
