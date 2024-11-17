# DFFNCE

## Ports

| Port | Size | Direction |
|------|------|-----------|
| CE | 1 | input |
| CLEAR | 1 | input |
| CLK | 1 | input |
| D | 1 | input |
| Q | 1 | output |


## Parameters

| Parameter | Default Value |
|-----------|---------------|
| INIT | 0 (0b0) |


## Verilog Instantiation
```verilog
DFFNCE #(
    .INIT(INIT)
) dffnce_inst (
    .CE(CE),
    .CLEAR(CLEAR),
    .CLK(CLK),
    .D(D),
    .Q(Q)
);
```
