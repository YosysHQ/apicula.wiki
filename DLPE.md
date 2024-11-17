# DLPE

## Ports

| Port | Size | Direction |
|------|------|-----------|
| D | 1 | input |
| G | 1 | input |
| GE | 1 | input |
| PRESET | 1 | input |
| Q | 1 | output |


## Parameters

| Parameter | Default Value |
|-----------|---------------|
| INIT | 1 (0b1) |


## Verilog Instantiation
```verilog
DLPE #(
    .INIT(INIT)
) dlpe_inst (
    .D(D),
    .G(G),
    .GE(GE),
    .PRESET(PRESET),
    .Q(Q)
);
```
