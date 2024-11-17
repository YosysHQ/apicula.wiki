The Gowin IDES4 primitive is a 1-to-4 deserializer that takes a 1-bit serial input and produces a 4-bit parallel output. It realizes 1:4 serial parallel conversion, where the data is shifted by one bit per pulse, and the output data can be adjusted in sequence using the CALIB signal. The IDES4 primitive supports CALIB to adjust the sequence of output data and provides data output to FPGA logic at the same clock edge.


This device is supported in Apicula.
## Ports

| Port | Size | Direction |
|------|------|-----------|
| CALIB | 1 | input |
| D | 1 | input |
| FCLK | 1 | input |
| PCLK | 1 | input |
| Q0 | 1 | output |
| Q1 | 1 | output |
| Q2 | 1 | output |
| Q3 | 1 | output |
| RESET | 1 | input |


## Parameters

| Parameter | Default Value |
|-----------|---------------|
| GSREN | false |
| LSREN | true |


## Verilog Instantiation
```verilog
IDES4 #(
    .GSREN(GSREN),
    .LSREN(LSREN)
) ides4_inst (
    .CALIB(CALIB),
    .D(D),
    .FCLK(FCLK),
    .PCLK(PCLK),
    .Q0(Q0),
    .Q1(Q1),
    .Q2(Q2),
    .Q3(Q3),
    .RESET(RESET)
);
```
