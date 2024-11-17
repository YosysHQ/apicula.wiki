# DLN

## Ports

| Port | Size | Direction |
|------|------|-----------|
| D | 1 | input |
| G | 1 | input |
| Q | 1 | output |


## Parameters

| Parameter | Default Value |
|-----------|---------------|
| INIT | 0 (0b0) |


## Verilog Instantiation
```verilog
DLN #(
    .INIT(INIT)
) dln_inst (
    .D(D),
    .G(G),
    .Q(Q)
);
```
