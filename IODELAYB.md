The IODELAYB primitive provides a total of 128 (0 to 127) delay in each IO module, adding more delay adjustments compared to the IODELAY primitive. It can be used for I/O logic input, but not for I/O logic output.


This device is not yet supported in Apicula
## Ports

| Port | Size | Direction |
|------|------|-----------|
| DAADJ | 2 | input |
| DAO | 1 | output |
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
| DELAY\_MUX | 0 (0b00) |


## Verilog Instantiation
```verilog
IODELAYB #(
    .C_STATIC_DLY(C_STATIC_DLY),
    .DA_SEL(DA_SEL),
    .DELAY_MUX(DELAY_MUX)
) iodelayb_inst (
    .DAADJ(DAADJ),
    .DAO(DAO),
    .DF(DF),
    .DI(DI),
    .DO(DO),
    .SDTAP(SDTAP),
    .SETN(SETN),
    .VALUE(VALUE)
);
```
