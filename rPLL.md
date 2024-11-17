Here is a summary of the functionality of the Gowin rPLL primitive based on the provided text:

The Gowin rPLL (rational Phase-Locked Loop) primitive adjusts clock phase, duty cycle, frequency (multiplication and division), to generate output clocks with different phases and frequencies. It can multiply or divide the input clock frequency by a factor determined by FBDIV and IDIV, respectively, resulting in an output clock frequency of fCLKOUT = (fCLKIN * FBDIV) / IDIV. Additionally, it can adjust the output clock duty cycle based on the ODIV value, with the output clock frequency being fVCO = fCLKOUT * ODIV.


This device is supported in Apicula.
## Ports

| Port | Size | Direction |
|------|------|-----------|
| CLKFB | 1 | input |
| CLKIN | 1 | input |
| CLKOUT | 1 | output |
| CLKOUTD | 1 | output |
| CLKOUTD3 | 1 | output |
| CLKOUTP | 1 | output |
| DUTYDA | 4 | input |
| FBDSEL | 6 | input |
| FDLY | 4 | input |
| IDSEL | 6 | input |
| LOCK | 1 | output |
| ODSEL | 6 | input |
| PSDA | 4 | input |
| RESET | 1 | input |
| RESET\_P | 1 | input |


## Parameters

| Parameter | Default Value |
|-----------|---------------|
| CLKFB\_SEL | internal |
| CLKOUTD3\_SRC | CLKOUT |
| CLKOUTD\_BYPASS | false |
| CLKOUTD\_SRC | CLKOUT |
| CLKOUTP\_BYPASS | false |
| CLKOUTP\_DLY\_STEP | 0 (0b00000000000000000000000000000000) |
| CLKOUTP\_FT\_DIR | 1 (0b1) |
| CLKOUT\_BYPASS | false |
| CLKOUT\_DLY\_STEP | 0 (0b00000000000000000000000000000000) |
| CLKOUT\_FT\_DIR | 1 (0b1) |
| DEVICE | GW1N-1 |
| DUTYDA\_SEL | 1000  |
| DYN\_DA\_EN | false |
| DYN\_FBDIV\_SEL | false |
| DYN\_IDIV\_SEL | false |
| DYN\_ODIV\_SEL | false |
| DYN\_SDIV\_SEL | 2 (0b00000000000000000000000000000010) |
| FBDIV\_SEL | 0 (0b00000000000000000000000000000000) |
| FCLKIN | 100.0 |
| IDIV\_SEL | 0 (0b00000000000000000000000000000000) |
| ODIV\_SEL | 8 (0b00000000000000000000000000001000) |
| PSDA\_SEL | 0000  |


## Verilog Instantiation
```verilog
rPLL #(
    .CLKFB_SEL(CLKFB_SEL),
    .CLKOUTD3_SRC(CLKOUTD3_SRC),
    .CLKOUTD_BYPASS(CLKOUTD_BYPASS),
    .CLKOUTD_SRC(CLKOUTD_SRC),
    .CLKOUTP_BYPASS(CLKOUTP_BYPASS),
    .CLKOUTP_DLY_STEP(CLKOUTP_DLY_STEP),
    .CLKOUTP_FT_DIR(CLKOUTP_FT_DIR),
    .CLKOUT_BYPASS(CLKOUT_BYPASS),
    .CLKOUT_DLY_STEP(CLKOUT_DLY_STEP),
    .CLKOUT_FT_DIR(CLKOUT_FT_DIR),
    .DEVICE(DEVICE),
    .DUTYDA_SEL(DUTYDA_SEL),
    .DYN_DA_EN(DYN_DA_EN),
    .DYN_FBDIV_SEL(DYN_FBDIV_SEL),
    .DYN_IDIV_SEL(DYN_IDIV_SEL),
    .DYN_ODIV_SEL(DYN_ODIV_SEL),
    .DYN_SDIV_SEL(DYN_SDIV_SEL),
    .FBDIV_SEL(FBDIV_SEL),
    .FCLKIN(FCLKIN),
    .IDIV_SEL(IDIV_SEL),
    .ODIV_SEL(ODIV_SEL),
    .PSDA_SEL(PSDA_SEL)
) rpll_inst (
    .CLKFB(CLKFB),
    .CLKIN(CLKIN),
    .CLKOUT(CLKOUT),
    .CLKOUTD(CLKOUTD),
    .CLKOUTD3(CLKOUTD3),
    .CLKOUTP(CLKOUTP),
    .DUTYDA(DUTYDA),
    .FBDSEL(FBDSEL),
    .FDLY(FDLY),
    .IDSEL(IDSEL),
    .LOCK(LOCK),
    .ODSEL(ODSEL),
    .PSDA(PSDA),
    .RESET(RESET),
    .RESET_P(RESET_P)
);
```
