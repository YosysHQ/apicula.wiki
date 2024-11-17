The MULT27X36 primitive implements 27-bit x 36-bit multiplication. It takes two inputs, A[26:0] and B[35:0], and produces a 62-bit output DOUT[62:0]. The input values are stored in registers, and the operation is controlled by clock (CLK), enable (CE), and reset (RESET) signals.


This device is not yet supported in Apicula
## Ports

| Port | Size | Direction |
|------|------|-----------|
| A | 27 | input |
| B | 36 | input |
| CE | 2 | input |
| CLK | 2 | input |
| D | 26 | input |
| DOUT | 63 | output |
| PADDSUB | 1 | input |
| PSEL | 1 | input |
| RESET | 2 | input |


## Parameters

| Parameter | Default Value |
|-----------|---------------|
| AREG\_CE | CE0 |
| AREG\_CLK | BYPASS |
| AREG\_RESET | RESET0 |
| BREG\_CE | CE0 |
| BREG\_CLK | BYPASS |
| BREG\_RESET | RESET0 |
| DREG\_CE | CE0 |
| DREG\_CLK | BYPASS |
| DREG\_RESET | RESET0 |
| DYN\_P\_ADDSUB | FALSE |
| DYN\_P\_SEL | FALSE |
| MULT\_RESET\_MODE | SYNC |
| OREG\_CE | CE0 |
| OREG\_CLK | BYPASS |
| OREG\_RESET | RESET0 |
| PADDSUB\_IREG\_CE | CE0 |
| PADDSUB\_IREG\_CLK | BYPASS |
| PADDSUB\_IREG\_RESET | RESET0 |
| PREG\_CE | CE0 |
| PREG\_CLK | BYPASS |
| PREG\_RESET | RESET0 |
| PSEL\_IREG\_CE | CE0 |
| PSEL\_IREG\_CLK | BYPASS |
| PSEL\_IREG\_RESET | RESET0 |
| P\_ADDSUB | 0 (0b0) |
| P\_SEL | 0 (0b0) |


## Verilog Instantiation
```verilog
MULT27X36 #(
    .AREG_CE(AREG_CE),
    .AREG_CLK(AREG_CLK),
    .AREG_RESET(AREG_RESET),
    .BREG_CE(BREG_CE),
    .BREG_CLK(BREG_CLK),
    .BREG_RESET(BREG_RESET),
    .DREG_CE(DREG_CE),
    .DREG_CLK(DREG_CLK),
    .DREG_RESET(DREG_RESET),
    .DYN_P_ADDSUB(DYN_P_ADDSUB),
    .DYN_P_SEL(DYN_P_SEL),
    .MULT_RESET_MODE(MULT_RESET_MODE),
    .OREG_CE(OREG_CE),
    .OREG_CLK(OREG_CLK),
    .OREG_RESET(OREG_RESET),
    .PADDSUB_IREG_CE(PADDSUB_IREG_CE),
    .PADDSUB_IREG_CLK(PADDSUB_IREG_CLK),
    .PADDSUB_IREG_RESET(PADDSUB_IREG_RESET),
    .PREG_CE(PREG_CE),
    .PREG_CLK(PREG_CLK),
    .PREG_RESET(PREG_RESET),
    .PSEL_IREG_CE(PSEL_IREG_CE),
    .PSEL_IREG_CLK(PSEL_IREG_CLK),
    .PSEL_IREG_RESET(PSEL_IREG_RESET),
    .P_ADDSUB(P_ADDSUB),
    .P_SEL(P_SEL)
) mult27x36_inst (
    .A(A),
    .B(B),
    .CE(CE),
    .CLK(CLK),
    .D(D),
    .DOUT(DOUT),
    .PADDSUB(PADDSUB),
    .PSEL(PSEL),
    .RESET(RESET)
);
```
