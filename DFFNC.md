# DFFNC

## Ports

| Port | Size | Direction |
|------|------|-----------|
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
DFFNC #(
    .INIT(INIT)
) dffnc_inst (
    .CLEAR(CLEAR),
    .CLK(CLK),
    .D(D),
    .Q(Q)
);
```
