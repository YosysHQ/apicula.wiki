The DLE (Data Latch with Latch Enable) primitive enables or disables data from being stored in a latch, depending on the active-high control signal G. When G is high, the latch can store input data D; when G is low, the latch remains unchanged, retaining its previous value.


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
