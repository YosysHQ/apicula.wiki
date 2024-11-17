


This device is not yet supported in Apicula
## Ports

| Port | Size | Direction |
|------|------|-----------|
| CLKIN | 1 | input |
| LOCK | 1 | output |
| RESET | 1 | input |
| STEP | 8 | output |
| STOP | 1 | input |
| UPDNCNTL | 1 | input |


## Parameters

| Parameter | Default Value |
|-----------|---------------|
| CODESCAL | 000  |
| DIV\_SEL | 0 (0b0) |
| DLL\_FORCE | 0 (0b00000000000000000000000000000000) |
| SCAL\_EN | true |


## Verilog Instantiation
```verilog
DLL #(
    .CODESCAL(CODESCAL),
    .DIV_SEL(DIV_SEL),
    .DLL_FORCE(DLL_FORCE),
    .SCAL_EN(SCAL_EN)
) dll_inst (
    .CLKIN(CLKIN),
    .LOCK(LOCK),
    .RESET(RESET),
    .STEP(STEP),
    .STOP(STOP),
    .UPDNCNTL(UPDNCNTL)
);
```
