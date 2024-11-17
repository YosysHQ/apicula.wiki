# DLCE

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
