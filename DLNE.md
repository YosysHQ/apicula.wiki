The DLNE (Data Latch with Latch Enable and Inverted Gate) primitive is a latch that enables control through its function, with a control signal G that is active-low. It takes in data D, control signal G, clock enable CE, and outputs Q. The initial value of DLNE is 1'b0, as specified by the INIT parameter.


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
