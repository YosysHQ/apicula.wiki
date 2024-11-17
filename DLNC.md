# DLNC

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
DLNC #(
    .INIT(INIT)
) dlnc_inst (
    .CLEAR(CLEAR),
    .D(D),
    .G(G),
    .Q(Q)
);
```
