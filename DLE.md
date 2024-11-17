# DLE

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
