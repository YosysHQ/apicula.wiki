The Gowin DLC primitive is a latch with the function of clear, which means it can store data (D) when a control signal G and an asynchronous clear signal CLEAR are high. The stored data is available at the output Q.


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
DLC #(
    .INIT(INIT)
) dlc_inst (
    .CLEAR(CLEAR),
    .D(D),
    .G(G),
    .Q(Q)
);
```
