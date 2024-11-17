The Gowin FLASH64KZ primitive is a user Flash with a size of 64 Kbits, featuring non-volatile and power-off saving functions. It has 10,000 write cycles, supports page erasure (2,048 bytes per page), and has quick page erasure/write operation capabilities. The access time is 25ns (Max) and the program time is 16μs (Max). Additionally, it takes 120ms (Max) to erase a page, and its electric current varies depending on read or write/erase operations.


This device is supported in Apicula.
## Ports

| Port | Size | Direction |
|------|------|-----------|
| DIN | 32 | input |
| DOUT | 32 | output |
| ERASE | 1 | input |
| NVSTR | 1 | input |
| PROG | 1 | input |
| SE | 1 | input |
| XADR | 5 | input |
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
FLASH64KZ #(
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
) flash64kz_inst (
    .DIN(DIN),
    .DOUT(DOUT),
    .ERASE(ERASE),
    .NVSTR(NVSTR),
    .PROG(PROG),
    .SE(SE),
    .XADR(XADR),
    .XE(XE),
    .YADR(YADR),
    .YE(YE)
);
```
