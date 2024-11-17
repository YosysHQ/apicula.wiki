The IDDR\_MEM (Input Double Data Rate with Memory) primitive realizes double data rate input with memory, providing output data to FPGA logic at the same clock edge. It requires use with DQS and needs to be connected according to specific rules: ICLK connects the DQSR90 of DQS output signals and sends data to IDDR\_MEM, while WADDR [2: 0] connects to the WPOINT output signal and RADDR [2: 0] connects to the RPOINT output signal of DQS. The frequency relation between PCLK and ICLK is defined as PCLK = ICLK * ff, where ff can be determined based on the DLLSTEP value of DQS.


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
