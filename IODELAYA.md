


This device is not yet supported in Apicula
## Ports

| Port | Size | Direction |
|------|------|-----------|
| DF | 1 | output |
| DI | 1 | input |
| DO | 1 | output |
| SDTAP | 1 | input |
| SETN | 1 | input |
| VALUE | 1 | input |


## Parameters

| Parameter | Default Value |
|-----------|---------------|
| C\_STATIC\_DLY | 0 (0b00000000000000000000000000000000) |


## Verilog Instantiation
```verilog
IODELAYA #(
    .C_STATIC_DLY(C_STATIC_DLY)
) iodelaya_inst (
    .DF(DF),
    .DI(DI),
    .DO(DO),
    .SDTAP(SDTAP),
    .SETN(SETN),
    .VALUE(VALUE)
);
```
