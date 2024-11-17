# DLNPE

## Ports

| Port | Size | Direction |
|------|------|-----------|
| CE | 1 | input |
| D | 1 | input |
| G | 1 | input |
| PRESET | 1 | input |
| Q | 1 | output |


## Parameters

| Parameter | Default Value |
|-----------|---------------|
| INIT | 1 (0b1) |


## Verilog Instantiation
```verilog
DLNPE #(
    .INIT(INIT)
) dlnpe_inst (
    .CE(CE),
    .D(D),
    .G(G),
    .PRESET(PRESET),
    .Q(Q)
);
```
