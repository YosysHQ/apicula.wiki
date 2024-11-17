The FLASH96KA primitive has a size of 96 Kbits, supports sleep mode, has non-volatile and power-off save functions, and does not support initial value function. It is composed of row memory cells and column memory cells, with one row consisting of 64 column memory cells, each column being 32 bits. The row memory size is 2048 bits, and the primitive supports page erasure at 2048 bytes per page. Key features include 10,000 write cycles, data retention for over ten years, a 32-bit data width, and access times of up to 25ns with maximum program and page erase times of 16μs and 120ms respectively.


This device is not yet supported in Apicula
## Ports

| Port | Size | Direction |
|------|------|-----------|
| DIN | 32 | input |
| DOUT | 32 | output |
| ERASE | 1 | input |
| NVSTR | 1 | input |
| PROG | 1 | input |
| SE | 1 | input |
| SLEEP | 1 | input |
| XADR | 6 | input |
| XE | 1 | input |
| YADR | 6 | input |
| YE | 1 | input |


## Parameters

| Parameter | Default Value |
|-----------|---------------|
| ERA\_S1 | 1 (0b0001) |
| ERA\_S2 | 2 (0b0010) |
| ERA\_S3 | 3 (0b0011) |
| ERA\_S4 | 4 (0b0100) |
| ERA\_S5 | 5 (0b0101) |
| IDLE | 0 (0b0000) |
| PRO\_S1 | 6 (0b0110) |
| PRO\_S2 | 7 (0b0111) |
| PRO\_S3 | 8 (0b1000) |
| PRO\_S4 | 9 (0b1001) |
| PRO\_S5 | 10 (0b1010) |
| RD\_S1 | 11 (0b1011) |
| RD\_S2 | 12 (0b1100) |


## Verilog Instantiation
```verilog
FLASH96KA #(
    .ERA_S1(ERA_S1),
    .ERA_S2(ERA_S2),
    .ERA_S3(ERA_S3),
    .ERA_S4(ERA_S4),
    .ERA_S5(ERA_S5),
    .IDLE(IDLE),
    .PRO_S1(PRO_S1),
    .PRO_S2(PRO_S2),
    .PRO_S3(PRO_S3),
    .PRO_S4(PRO_S4),
    .PRO_S5(PRO_S5),
    .RD_S1(RD_S1),
    .RD_S2(RD_S2)
) flash96ka_inst (
    .DIN(DIN),
    .DOUT(DOUT),
    .ERASE(ERASE),
    .NVSTR(NVSTR),
    .PROG(PROG),
    .SE(SE),
    .SLEEP(SLEEP),
    .XADR(XADR),
    .XE(XE),
    .YADR(YADR),
    .YE(YE)
);
```
