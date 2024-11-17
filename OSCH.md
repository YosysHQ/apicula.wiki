The on-chip oscillator (OSCH) provides a clock source for MSPI programming and user designs, offering up to 64 possible output frequencies based on setting a single parameter called "FREQ\_DIV", which can range from 2 to 128. The output frequency is calculated using the formula f\_CLKOUT = 240MHz/FREQ\_DIV, with FREQ\_DIV being an even number only.


This device is supported in Apicula.
## Ports

| Port | Size | Direction |
|------|------|-----------|
| OSCOUT | 1 | output |


## Parameters

| Parameter | Default Value |
|-----------|---------------|
| FREQ\_DIV | 96 (0b00000000000000000000000001100000) |


## Verilog Instantiation
```verilog
OSCH #(
    .FREQ_DIV(FREQ_DIV)
) osch_inst (
    .OSCOUT(OSCOUT)
);
```
