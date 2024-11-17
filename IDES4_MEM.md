The IDES4\_MEM primitive realizes 1:4 serial-parallel conversion with memory. It takes in data from a serializer at the rising edge of ICLK, and outputs four parallel bits (Q0, Q1, Q2, and Q3) to the FPGA logic at the same clock edge. The output data is provided after shifting each pulse data by one bit, resulting in the original data being restored after four shifts. The primitive also supports CALIB to adjust the sequence of output data and determines phase relationships between PCLK, FCLK, and ICLK based on a DLLSTEP value from DQS.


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


## Parameters

| Parameter | Default Value |
|-----------|---------------|
| GSREN |   |
| ID |   |
| LSREN |   |


## Verilog Instantiation
```verilog
IDES4_MEM #(
    .GSREN(GSREN),
    .ID(ID),
    .LSREN(LSREN)
) ides4_mem_inst (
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
