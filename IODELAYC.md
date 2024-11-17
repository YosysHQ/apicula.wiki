The IOWIN IODELAYC module provides a total of 128 (0 to 127) delays, adding more delay adjustments compared to IODELAY. It can only be used for I/O logic input, not for I/O logic output.


This device is not yet supported in Apicula
## Ports

| Port | Size | Direction |
|------|------|-----------|
| DAADJ | 2 | input |
| DAO | 1 | output |
| DASEL | 2 | input |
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
| DA\_SEL | 0 (0b00) |
| DYN\_DA\_SEL | false |


## Verilog Instantiation
```verilog
IODELAYC #(
    .C_STATIC_DLY(C_STATIC_DLY),
    .DA_SEL(DA_SEL),
    .DYN_DA_SEL(DYN_DA_SEL)
) iodelayc_inst (
    .DAADJ(DAADJ),
    .DAO(DAO),
    .DASEL(DASEL),
    .DF(DF),
    .DI(DI),
    .DO(DO),
    .SDTAP(SDTAP),
    .SETN(SETN),
    .VALUE(VALUE)
);
```
