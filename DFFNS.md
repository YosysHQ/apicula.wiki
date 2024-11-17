# DFFNS

## Ports

| Port | Size | Direction |
|------|------|-----------|
| CLK | 1 | input |
| D | 1 | input |
| Q | 1 | output |
| SET | 1 | input |


## Parameters

| Parameter | Default Value |
|-----------|---------------|
| INIT | 1 (0b1) |


## Verilog Instantiation
```verilog
DFFNS #(
    .INIT(INIT)
) dffns_inst (
    .CLK(CLK),
    .D(D),
    .Q(Q),
    .SET(SET)
);
```
