# ODDR\_MEM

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
