# CLKDIV Related Components

## CLKDIV

The Gowin CLKDIV primitive is a clock frequency divider that generates a divider clock with the same phase as the input clock. It supports various division modes, including 2/3.5/4/5 frequency division for some devices, and 2/3.5/4/5 frequency division for other devices. The CALIB signal can be used to adjust the output clock phase in conjunction with IOLOGIC, resulting in different phase adjustments per falling edge and cycle based on the specific division mode (e.g., 180 degrees every 2 falling edges for a 2x divider).


This device is supported in Apicula.
## Ports

| Port | Size | Direction |
|------|------|-----------|
| CALIB | 1 | input |
| CLKOUT | 1 | output |
| HCLKIN | 1 | input |
| RESETN | 1 | input |


## Parameters

| Parameter | Default Value |
|-----------|---------------|
| DIV\_MODE | 2 |


## Verilog Instantiation
```verilog
CLKDIV #(
    .DIV_MODE(DIV_MODE)
) clkdiv_inst (
    .CALIB(CALIB),
    .CLKOUT(CLKOUT),
    .HCLKIN(HCLKIN),
    .RESETN(RESETN)
);
```


## CLKDIV2

The CLKDIV2 is a clock divider that generates a divide-by-two clock with the same phase as the input clock. It can only drive specific clocks, including FCLK of IOLOGIC, CLKIN and CLKFB of PLL, FCLK of DQS, HCLKIN of CLKDIV, and DDRDLL of CLKIN.


This device is supported in Apicula.
## Ports

| Port | Size | Direction |
|------|------|-----------|
| CLKOUT | 1 | output |
| HCLKIN | 1 | input |
| RESETN | 1 | input |


## Verilog Instantiation
```verilog
CLKDIV2 clkdiv2_inst (
    .CLKOUT(CLKOUT),
    .HCLKIN(HCLKIN),
    .RESETN(RESETN)
);
```


## CLKDIVG

The CLKDIVG is a clock divider module that generates a divider clock with the same phase as the input clock; there is only one CLKDIVG with a fixed position. Its input is from fixed IO and its functions are the same as those of CLKDIV.


This device is not yet supported in Apicula
## Ports

| Port | Size | Direction |
|------|------|-----------|
| CALIB | 1 | input |
| CLKIN | 1 | input |
| CLKOUT | 1 | output |
| RESETN | 1 | input |


## Parameters

| Parameter | Default Value |
|-----------|---------------|
| DIV\_MODE | 2 |
| GSREN | false |


## Verilog Instantiation
```verilog
CLKDIVG #(
    .DIV_MODE(DIV_MODE),
    .GSREN(GSREN)
) clkdivg_inst (
    .CALIB(CALIB),
    .CLKIN(CLKIN),
    .CLKOUT(CLKOUT),
    .RESETN(RESETN)
);
```


