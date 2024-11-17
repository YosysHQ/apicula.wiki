The 1-to-8 Deserializer (IDES8) primitive is a deserializer that converts 1 bit of serial input into 8 bits of parallel output. It provides output data at the same clock edge as the input and supports CALIB to adjust the sequence of output data, which is shifted by one bit per pulse. After four shifts, the output data will be the same as before the shift. The primary clock (PCLK) is typically obtained by dividing the high-speed clock (FCLK) frequency by 14.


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
| Q4 | 1 | output |
| Q5 | 1 | output |
| Q6 | 1 | output |
| Q7 | 1 | output |
| RESET | 1 | input |


## Parameters

| Parameter | Default Value |
|-----------|---------------|
| GSREN | false |
| LSREN | true |


## Verilog Instantiation
```verilog
IDES8 #(
    .GSREN(GSREN),
    .LSREN(LSREN)
) ides8_inst (
    .CALIB(CALIB),
    .D(D),
    .FCLK(FCLK),
    .PCLK(PCLK),
    .Q0(Q0),
    .Q1(Q1),
    .Q2(Q2),
    .Q3(Q3),
    .Q4(Q4),
    .Q5(Q5),
    .Q6(Q6),
    .Q7(Q7),
    .RESET(RESET)
);
```
