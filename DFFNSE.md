# DFFNSE

## Ports

| Port | Size | Direction |
|------|------|-----------|
| CE | 1 | input |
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
DFFNSE #(
    .INIT(INIT)
) dffnse_inst (
    .CE(CE),
    .CLK(CLK),
    .D(D),
    .Q(Q),
    .SET(SET)
);
```
