# DLNCE

## Ports

| Port | Size | Direction |
|------|------|-----------|
| CE | 1 | input |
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
DLNCE #(
    .INIT(INIT)
) dlnce_inst (
    .CE(CE),
    .CLEAR(CLEAR),
    .D(D),
    .G(G),
    .Q(Q)
);
```
