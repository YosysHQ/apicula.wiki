The OSER8\_MEM primitive realizes 8:1 parallel serial conversion, outputting data from the primitive according to the TCLK clock edge, with Q0 being the serial output and Q1 serving as the OEN signal for IOBUF/TBUF connected to Q0.


This device is not yet supported in Apicula
## Ports

| Port | Size | Direction |
|------|------|-----------|
| D0 | 1 | input |
| D1 | 1 | input |
| D2 | 1 | input |
| D3 | 1 | input |
| D4 | 1 | input |
| D5 | 1 | input |
| D6 | 1 | input |
| D7 | 1 | input |
| FCLK | 1 | input |
| PCLK | 1 | input |
| Q0 | 1 | output |
| Q1 | 1 | output |
| RESET | 1 | input |
| TCLK | 1 | input |
| TX0 | 1 | input |
| TX1 | 1 | input |
| TX2 | 1 | input |
| TX3 | 1 | input |


## Parameters

| Parameter | Default Value |
|-----------|---------------|
| HWL | false |
| TCLK\_SOURCE | DQSW |
| TXCLK\_POL | 0 (0b0) |


## Verilog Instantiation
```verilog
OSER8_MEM #(
    .HWL(HWL),
    .TCLK_SOURCE(TCLK_SOURCE),
    .TXCLK_POL(TXCLK_POL)
) oser8_mem_inst (
    .D0(D0),
    .D1(D1),
    .D2(D2),
    .D3(D3),
    .D4(D4),
    .D5(D5),
    .D6(D6),
    .D7(D7),
    .FCLK(FCLK),
    .PCLK(PCLK),
    .Q0(Q0),
    .Q1(Q1),
    .RESET(RESET),
    .TCLK(TCLK),
    .TX0(TX0),
    .TX1(TX1),
    .TX2(TX2),
    .TX3(TX3)
);
```
