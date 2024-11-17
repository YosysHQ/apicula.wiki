The 1 to 4 Deserializer with Memory (IDES4\_MEM) realizes 1:4 serial-parallel conversion, where each pulse data is shifted by one bit. After four shifts, the output data will be the same as the data before the shift. The ICLK connects the output signal DQSR90 of DQS and sends data to IDES4\_MEM according to the ICLK clock edge, while WADDR [2: 0] and RADDR [2: 0] connect to the output signals WPOINT and RPOINT of DQS, respectively.


This device is not yet supported in Apicula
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
