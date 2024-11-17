The DLLDLY primitive is a clock delay module that adjusts the input clock according to the CSTEP or DLLSTEP signal, generating the corresponding phase delay to get the delayed output based on CLKIN. The delay step size of CSTEP/DLLSTEP is about 12.5ps, and delay adjustment supports static, dynamic, and adaptive modes.


This device is not yet supported in Apicula
## Ports

| Port | Size | Direction |
|------|------|-----------|
| CLKIN | 1 | input |
| CLKOUT | 1 | output |
| CSTEP | 8 | input |
| DLLSTEP | 8 | input |
| FLAG | 1 | output |
| LOADN | 1 | input |
| MOVE | 1 | input |


## Parameters

| Parameter | Default Value |
|-----------|---------------|
| ADAPT\_EN | FALSE |
| DLY\_ADJ | 0 (0b00000000000000000000000000000000) |
| DLY\_SIGN | 0 (0b0) |
| DYN\_DLY\_EN | FALSE |
| STEP\_SEL | 0 (0b0) |


## Verilog Instantiation
```verilog
DLLDLY #(
    .ADAPT_EN(ADAPT_EN),
    .DLY_ADJ(DLY_ADJ),
    .DLY_SIGN(DLY_SIGN),
    .DYN_DLY_EN(DYN_DLY_EN),
    .STEP_SEL(STEP_SEL)
) dlldly_inst (
    .CLKIN(CLKIN),
    .CLKOUT(CLKOUT),
    .CSTEP(CSTEP),
    .DLLSTEP(DLLSTEP),
    .FLAG(FLAG),
    .LOADN(LOADN),
    .MOVE(MOVE)
);
```
