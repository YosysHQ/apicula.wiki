The IDDRC primitive provides a dual data rate input with asynchronous clear functionality. It has two output signals, Q0 and Q1, which are clocked at the same edge as the input clock signal (CLK). The primitive also features an asynchronous reset input signal (CLEAR) that can be used to clear the outputs. The IDDRC primitive is similar in functionality to the IDDR primitive, but with the added feature of asynchronous clearing.


This device is not yet supported in Apicula
## Ports

| Port | Size | Direction |
|------|------|-----------|
| CLEAR | 1 | input |
| CLK | 1 | input |
| D | 1 | input |
| Q0 | 1 | output |
| Q1 | 1 | output |


## Parameters

| Parameter | Default Value |
|-----------|---------------|
| Q0\_INIT | 0 (0b0) |
| Q1\_INIT | 0 (0b0) |


## Verilog Instantiation
```verilog
IDDRC #(
    .Q0_INIT(Q0_INIT),
    .Q1_INIT(Q1_INIT)
) iddrc_inst (
    .CLEAR(CLEAR),
    .CLK(CLK),
    .D(D),
    .Q0(Q0),
    .Q1(Q1)
);
```
