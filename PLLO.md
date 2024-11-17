The Gowin PLLO primitive supports four clock outputs and adjusts frequency, phase, and duty cycle based on a given input clock. It can multiply or divide the input clock frequency by adjustable factors, allowing for different output clocks of various phases and frequencies. The input clock frequency must be set within the specified range described in the FPGA Product Datasheet to ensure correct operation.


This device is not yet supported in Apicula
## Ports

| Port | Size | Direction |
|------|------|-----------|
| CLKFB | 1 | input |
| CLKIN | 1 | input |
| CLKOUTA | 1 | output |
| CLKOUTB | 1 | output |
| CLKOUTC | 1 | output |
| CLKOUTD | 1 | output |
| DTA | 4 | input |
| DTB | 4 | input |
| ENCLKA | 1 | input |
| ENCLKB | 1 | input |
| ENCLKC | 1 | input |
| ENCLKD | 1 | input |
| FBDSEL | 6 | input |
| ICPSEL | 5 | input |
| IDSEL | 6 | input |
| LOCK | 1 | output |
| LPFRES | 3 | input |
| ODSELA | 7 | input |
| ODSELB | 7 | input |
| ODSELC | 7 | input |
| ODSELD | 7 | input |
| PSDIR | 1 | input |
| PSPULSE | 1 | input |
| PSSEL | 2 | input |
| RESET | 1 | input |
| RESET\_I | 1 | input |
| RESET\_P | 1 | input |
| RESET\_S | 1 | input |


## Parameters

| Parameter | Default Value |
|-----------|---------------|
| CLKA\_IN\_SEL | 0 (0b00) |
| CLKA\_OUT\_SEL | 0 (0b0) |
| CLKB\_IN\_SEL | 0 (0b00) |
| CLKB\_OUT\_SEL | 0 (0b0) |
| CLKC\_IN\_SEL | 0 (0b00) |
| CLKC\_OUT\_SEL | 0 (0b0) |
| CLKD\_IN\_SEL | 0 (0b00) |
| CLKD\_OUT\_SEL | 0 (0b0) |
| CLKFB\_SEL | INTERNAL |
| CLKOUTA\_DT\_DIR | 1 (0b1) |
| CLKOUTA\_DT\_STEP | 0 (0b00000000000000000000000000000000) |
| CLKOUTA\_EN | TRUE |
| CLKOUTB\_DT\_DIR | 1 (0b1) |
| CLKOUTB\_DT\_STEP | 0 (0b00000000000000000000000000000000) |
| CLKOUTB\_EN | TRUE |
| CLKOUTC\_EN | TRUE |
| CLKOUTD\_EN | TRUE |
| DTMS\_ENB | FALSE |
| DTMS\_ENC | FALSE |
| DTMS\_END | FALSE |
| DYN\_DPA\_EN | FALSE |
| DYN\_DTA\_SEL | FALSE |
| DYN\_DTB\_SEL | FALSE |
| DYN\_FBDIV\_SEL | FALSE |
| DYN\_ICP\_SEL | FALSE |
| DYN\_IDIV\_SEL | FALSE |
| DYN\_ODIVA\_SEL | FALSE |
| DYN\_ODIVB\_SEL | FALSE |
| DYN\_ODIVC\_SEL | FALSE |
| DYN\_ODIVD\_SEL | FALSE |
| DYN\_PSB\_SEL | FALSE |
| DYN\_PSC\_SEL | FALSE |
| DYN\_PSD\_SEL | FALSE |
| DYN\_RES\_SEL | FALSE |
| FBDIV\_SEL | 0 (0b00000000000000000000000000000000) |
| FCLKIN | 100.0 |
| ICP\_SEL | xxxxx |
| IDIV\_SEL | 0 (0b00000000000000000000000000000000) |
| LPR\_REF | xxxxxxx |
| ODIVA\_SEL | 6 (0b00000000000000000000000000000110) |
| ODIVB\_SEL | 6 (0b00000000000000000000000000000110) |
| ODIVC\_SEL | 6 (0b00000000000000000000000000000110) |
| ODIVD\_SEL | 6 (0b00000000000000000000000000000110) |
| PSB\_COARSE | 1 (0b00000000000000000000000000000001) |
| PSB\_FINE | 0 (0b00000000000000000000000000000000) |
| PSC\_COARSE | 1 (0b00000000000000000000000000000001) |
| PSC\_FINE | 0 (0b00000000000000000000000000000000) |
| PSD\_COARSE | 1 (0b00000000000000000000000000000001) |
| PSD\_FINE | 0 (0b00000000000000000000000000000000) |
| RESET\_I\_EN | FALSE |
| RESET\_S\_EN | FALSE |


## Verilog Instantiation
```verilog
PLLO #(
    .CLKA_IN_SEL(CLKA_IN_SEL),
    .CLKA_OUT_SEL(CLKA_OUT_SEL),
    .CLKB_IN_SEL(CLKB_IN_SEL),
    .CLKB_OUT_SEL(CLKB_OUT_SEL),
    .CLKC_IN_SEL(CLKC_IN_SEL),
    .CLKC_OUT_SEL(CLKC_OUT_SEL),
    .CLKD_IN_SEL(CLKD_IN_SEL),
    .CLKD_OUT_SEL(CLKD_OUT_SEL),
    .CLKFB_SEL(CLKFB_SEL),
    .CLKOUTA_DT_DIR(CLKOUTA_DT_DIR),
    .CLKOUTA_DT_STEP(CLKOUTA_DT_STEP),
    .CLKOUTA_EN(CLKOUTA_EN),
    .CLKOUTB_DT_DIR(CLKOUTB_DT_DIR),
    .CLKOUTB_DT_STEP(CLKOUTB_DT_STEP),
    .CLKOUTB_EN(CLKOUTB_EN),
    .CLKOUTC_EN(CLKOUTC_EN),
    .CLKOUTD_EN(CLKOUTD_EN),
    .DTMS_ENB(DTMS_ENB),
    .DTMS_ENC(DTMS_ENC),
    .DTMS_END(DTMS_END),
    .DYN_DPA_EN(DYN_DPA_EN),
    .DYN_DTA_SEL(DYN_DTA_SEL),
    .DYN_DTB_SEL(DYN_DTB_SEL),
    .DYN_FBDIV_SEL(DYN_FBDIV_SEL),
    .DYN_ICP_SEL(DYN_ICP_SEL),
    .DYN_IDIV_SEL(DYN_IDIV_SEL),
    .DYN_ODIVA_SEL(DYN_ODIVA_SEL),
    .DYN_ODIVB_SEL(DYN_ODIVB_SEL),
    .DYN_ODIVC_SEL(DYN_ODIVC_SEL),
    .DYN_ODIVD_SEL(DYN_ODIVD_SEL),
    .DYN_PSB_SEL(DYN_PSB_SEL),
    .DYN_PSC_SEL(DYN_PSC_SEL),
    .DYN_PSD_SEL(DYN_PSD_SEL),
    .DYN_RES_SEL(DYN_RES_SEL),
    .FBDIV_SEL(FBDIV_SEL),
    .FCLKIN(FCLKIN),
    .ICP_SEL(ICP_SEL),
    .IDIV_SEL(IDIV_SEL),
    .LPR_REF(LPR_REF),
    .ODIVA_SEL(ODIVA_SEL),
    .ODIVB_SEL(ODIVB_SEL),
    .ODIVC_SEL(ODIVC_SEL),
    .ODIVD_SEL(ODIVD_SEL),
    .PSB_COARSE(PSB_COARSE),
    .PSB_FINE(PSB_FINE),
    .PSC_COARSE(PSC_COARSE),
    .PSC_FINE(PSC_FINE),
    .PSD_COARSE(PSD_COARSE),
    .PSD_FINE(PSD_FINE),
    .RESET_I_EN(RESET_I_EN),
    .RESET_S_EN(RESET_S_EN)
) pllo_inst (
    .CLKFB(CLKFB),
    .CLKIN(CLKIN),
    .CLKOUTA(CLKOUTA),
    .CLKOUTB(CLKOUTB),
    .CLKOUTC(CLKOUTC),
    .CLKOUTD(CLKOUTD),
    .DTA(DTA),
    .DTB(DTB),
    .ENCLKA(ENCLKA),
    .ENCLKB(ENCLKB),
    .ENCLKC(ENCLKC),
    .ENCLKD(ENCLKD),
    .FBDSEL(FBDSEL),
    .ICPSEL(ICPSEL),
    .IDSEL(IDSEL),
    .LOCK(LOCK),
    .LPFRES(LPFRES),
    .ODSELA(ODSELA),
    .ODSELB(ODSELB),
    .ODSELC(ODSELC),
    .ODSELD(ODSELD),
    .PSDIR(PSDIR),
    .PSPULSE(PSPULSE),
    .PSSEL(PSSEL),
    .RESET(RESET),
    .RESET_I(RESET_I),
    .RESET_P(RESET_P),
    .RESET_S(RESET_S)
);
```
