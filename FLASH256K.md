The FLASH256K primitive has a size of 256 Kbits, with non-volatile and power-off saving functions. It is composed of row memory cells and column memory cells, with one row consisting of 64 column memory cells. The column memory size is 32 bits, the row memory size is 2048 bits, and page erasure is supported in 2048 bytes per page. Other features include 10,000 write cycles, data retention for over ten years at +85℃, a data width of 32, access time of 25ns (Max), program time of 16μs (Max), page erasure time of 120ms (Max), and specific electric current requirements for read, write, and erase operations.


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
| XADR | 7 | input |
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
FLASH256K #(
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
) flash256k_inst (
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
