The ODDR\_MEM (Dual Data Rate Output with Memory) primitive, supported by the Gowin library, enables double data rate output with memory. It is used for transferring double data rate signals from FPGA devices, requiring the use of DQS (Data Strobe) signals. The TCLK input connects to either DQSW0 or DQSW270 of the DQS output signal and outputs data according to the TCLK clock edge. Two primary outputs are provided: Q0 (double rate data output) and Q1 (used for the OEN signal of IOBUF/TBUF connected to Q0). The frequency relationship between PCLK and TCLK is PCLK = TCLK/ff, where ff is a scaling factor that must be provided separately.


This device is not yet supported in Apicula
## Ports

| Port | Size | Direction |
|------|------|-----------|
| D0 | 1 | input |
| D1 | 1 | input |
| PCLK | 1 | input |
| Q0 | 1 | output |
| Q1 | 1 | output |
| RESET | 1 | input |
| TCLK | 1 | input |
| TX | 1 | input |


## Parameters

| Parameter | Default Value |
|-----------|---------------|
| TCLK\_SOURCE | DQSW |
| TXCLK\_POL | 0 (0b0) |


## Verilog Instantiation
```verilog
ODDR_MEM #(
    .TCLK_SOURCE(TCLK_SOURCE),
    .TXCLK_POL(TXCLK_POL)
) oddr_mem_inst (
    .D0(D0),
    .D1(D1),
    .PCLK(PCLK),
    .Q0(Q0),
    .Q1(Q1),
    .RESET(RESET),
    .TCLK(TCLK),
    .TX(TX)
);
```
