# IDES4\_MEM

## Ports

| Port | Size | Direction |
|------|------|-----------|
| CALIB | 1 | input |
| D | 1 | input |
| FCLK | 1 | input |
| ICLK | 1 | input |
| PCLK | 1 | input |
| Q0 | 1 | output |
| Q1 | 1 | output |
| Q2 | 1 | output |
| Q3 | 1 | output |
| RADDR | 3 | input |
| RESET | 1 | input |
| WADDR | 3 | input |


## Verilog Instantiation
```verilog
IDES4_MEM ides4_mem_inst (
    .CALIB(CALIB),
    .D(D),
    .FCLK(FCLK),
    .ICLK(ICLK),
    .PCLK(PCLK),
    .Q0(Q0),
    .Q1(Q1),
    .Q2(Q2),
    .Q3(Q3),
    .RADDR(RADDR),
    .RESET(RESET),
    .WADDR(WADDR)
);
```
