# FLASH128K

## Ports

| Port | Size | Direction |
|------|------|-----------|
| ADDR | 15 | input |
| AE | 1 | input |
| CS | 1 | input |
| DIN | 32 | input |
| DOUT | 32 | output |
| IFREN | 1 | input |
| MASE | 1 | input |
| NVSTR | 1 | input |
| OE | 1 | input |
| PCLK | 1 | input |
| PROG | 1 | input |
| RESETN | 1 | input |
| SERA | 1 | input |
| TBIT | 1 | output |


## Parameters

| Parameter | Default Value |
|-----------|---------------|
| IDLE | 0 (0b0000) |
| MASE\_S1 | 11 (0b1011) |
| MASE\_S2 | 12 (0b1100) |
| MASE\_S3 | 13 (0b1101) |
| MASE\_S4 | 14 (0b1110) |
| PROG\_S1 | 3 (0b0011) |
| PROG\_S2 | 4 (0b0100) |
| PROG\_S3 | 5 (0b0101) |
| PROG\_S4 | 6 (0b0110) |
| READ\_S1 | 1 (0b0001) |
| READ\_S2 | 2 (0b0010) |
| SERA\_S1 | 7 (0b0111) |
| SERA\_S2 | 8 (0b1000) |
| SERA\_S3 | 9 (0b1001) |
| SERA\_S4 | 10 (0b1010) |


## Verilog Instantiation
```verilog
FLASH128K #(
    .IDLE(IDLE),
    .MASE_S1(MASE_S1),
    .MASE_S2(MASE_S2),
    .MASE_S3(MASE_S3),
    .MASE_S4(MASE_S4),
    .PROG_S1(PROG_S1),
    .PROG_S2(PROG_S2),
    .PROG_S3(PROG_S3),
    .PROG_S4(PROG_S4),
    .READ_S1(READ_S1),
    .READ_S2(READ_S2),
    .SERA_S1(SERA_S1),
    .SERA_S2(SERA_S2),
    .SERA_S3(SERA_S3),
    .SERA_S4(SERA_S4)
) flash128k_inst (
    .ADDR(ADDR),
    .AE(AE),
    .CS(CS),
    .DIN(DIN),
    .DOUT(DOUT),
    .IFREN(IFREN),
    .MASE(MASE),
    .NVSTR(NVSTR),
    .OE(OE),
    .PCLK(PCLK),
    .PROG(PROG),
    .RESETN(RESETN),
    .SERA(SERA),
    .TBIT(TBIT)
);
```
