The DLE (Data Latch with Latch Enable) primitive is a latch that enables control. The input signal G is active-high, meaning it must be high for the latch to function. This primitive holds the data input D if the latch enable signal G is asserted.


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
DLE #(
    .INIT(INIT)
) dle_inst (
    .CE(CE),
    .D(D),
    .G(G),
    .Q(Q)
);
```
