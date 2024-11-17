


This device is not yet supported in Apicula
## Ports

| Port | Size | Direction |
|------|------|-----------|
| LOAD | 1 | input |
| SPIAD | 1 | input |


## Parameters

| Parameter | Default Value |
|-----------|---------------|
| MODE | 0 (0b00) |


## Verilog Instantiation
```verilog
SAMBA #(
    .MODE(MODE)
) samba_inst (
    .LOAD(LOAD),
    .SPIAD(SPIAD)
);
```
