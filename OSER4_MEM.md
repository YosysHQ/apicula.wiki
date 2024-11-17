The OSER4\_MEM primitive realizes 4:1 parallel serial conversion with memory, where the TCLK connects to the output signal DQSW0 or DQSW270 of DQS. It outputs data from the OSER4\_MEM according to the TCLK clock edge, and Q0 is the serial output, while Q1 is used for the OEN signal of IOBUF/TBUF connected to Q0. The frequency relation among PCLK, FCLK, and TCLK is 2:1:1 (PCLK:FCLK:TCLK), and the phase relationship between FCLK and TCLK can be determined by the DLLSTEP and WSTEP values of DQS.


This device is not yet supported in Apicula
## Ports

| Port | Size | Direction |
|------|------|-----------|
| D0 | 1 | input |
| D1 | 1 | input |
| D2 | 1 | input |
| D3 | 1 | input |
| FCLK | 1 | input |
| PCLK | 1 | input |
| Q0 | 1 | output |
| Q1 | 1 | output |
| RESET | 1 | input |
| TCLK | 1 | input |
| TX0 | 1 | input |
| TX1 | 1 | input |


## Parameters

| Parameter | Default Value |
|-----------|---------------|
| GSREN |   |
| HWL |   |
| ID |   |
| LSREN |   |
| TCLK\_SOURCE |   |
| TXCLK\_POL |   |


## Verilog Instantiation
```verilog
OSER4_MEM #(
    .GSREN(GSREN),
    .HWL(HWL),
    .ID(ID),
    .LSREN(LSREN),
    .TCLK_SOURCE(TCLK_SOURCE),
    .TXCLK_POL(TXCLK_POL)
) oser4_mem_inst (
    .D0(D0),
    .D1(D1),
    .D2(D2),
    .D3(D3),
    .FCLK(FCLK),
    .PCLK(PCLK),
    .Q0(Q0),
    .Q1(Q1),
    .RESET(RESET),
    .TCLK(TCLK),
    .TX0(TX0),
    .TX1(TX1)
);
```
