The DLNE primitive is a latch with enable control, where the control signal G is active-low. It takes in data D, clock enable CE, and outputs Q, with an initial value of 1'b0. The G input can be used to control the latch's behavior, but its specific functionality beyond being active-low is not specified.


This device is not yet supported in Apicula
## Ports

| Port | Size | Direction |
|------|------|-----------|
| CE | 1 | input |
| D | 1 | input |
| G | 1 | input |
| Q | 1 | output |


## Parameters

| Parameter | Default Value |
|-----------|---------------|
| INIT | 0 (0b0) |


## Verilog Instantiation
```verilog
DLNE #(
    .INIT(INIT)
) dlne_inst (
    .CE(CE),
    .D(D),
    .G(G),
    .Q(Q)
);
```
