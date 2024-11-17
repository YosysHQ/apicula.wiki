# DCS

## Ports

| Port | Size | Direction |
|------|------|-----------|
| CLK0 | 1 | input |
| CLK1 | 1 | input |
| CLK2 | 1 | input |
| CLK3 | 1 | input |
| CLKOUT | 1 | output |
| CLKSEL | 4 | input |
| SELFORCE | 1 | input |


## Parameters

| Parameter | Default Value |
|-----------|---------------|
| DCS\_MODE | RISING |


## Verilog Instantiation
```verilog
DCS #(
    .DCS_MODE(DCS_MODE)
) dcs_inst (
    .CLK0(CLK0),
    .CLK1(CLK1),
    .CLK2(CLK2),
    .CLK3(CLK3),
    .CLKOUT(CLKOUT),
    .CLKSEL(CLKSEL),
    .SELFORCE(SELFORCE)
);
```
