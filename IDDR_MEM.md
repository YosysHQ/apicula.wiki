The IDDR\_MEM primitive realizes double data rate input with memory. It output data is provided to FPGA logic at the same clock edge, requiring use with DQS. ICLK connects the DQSR90 of DQS output signals and sends data to IDDR\_MEM according to the ICLK clock edge. The frequency relation between PCLK and ICLK is PCLK = ICLK/ff, where ff is determined by the DLLSTEP value of DQS.


This device is not yet supported in Apicula
## Ports

| Port | Size | Direction |
|------|------|-----------|
| D | 1 | input |
| ICLK | 1 | input |
| PCLK | 1 | input |
| Q0 | 1 | output |
| Q1 | 1 | output |
| RADDR | 3 | input |
| RESET | 1 | input |
| WADDR | 3 | input |


## Verilog Instantiation
```verilog
IDDR_MEM iddr_mem_inst (
    .D(D),
    .ICLK(ICLK),
    .PCLK(PCLK),
    .Q0(Q0),
    .Q1(Q1),
    .RADDR(RADDR),
    .RESET(RESET),
    .WADDR(WADDR)
);
```
