The Gowin IDES14 primitive is a deserializer that converts 1 bit of serial input into 14 bits of parallel output. It supports calibration (CALIB) to adjust the sequence of output data, which can be shifted by one bit per pulse. The primary clock (PCLK) is typically derived from the high-speed clock (FCLK) frequency division.


This device is not yet supported in Apicula
## Ports

| Port | Size | Direction |
|------|------|-----------|
| CALIB | 1 | input |
| D | 1 | input |
| FCLK | 1 | input |
| PCLK | 1 | input |
| Q0 | 1 | output |
| Q1 | 1 | output |
| Q10 | 1 | output |
| Q11 | 1 | output |
| Q12 | 1 | output |
| Q13 | 1 | output |
| Q2 | 1 | output |
| Q3 | 1 | output |
| Q4 | 1 | output |
| Q5 | 1 | output |
| Q6 | 1 | output |
| Q7 | 1 | output |
| Q8 | 1 | output |
| Q9 | 1 | output |
| RESET | 1 | input |


## Verilog Instantiation
```verilog
IDES14 ides14_inst (
    .CALIB(CALIB),
    .D(D),
    .FCLK(FCLK),
    .PCLK(PCLK),
    .Q0(Q0),
    .Q1(Q1),
    .Q10(Q10),
    .Q11(Q11),
    .Q12(Q12),
    .Q13(Q13),
    .Q2(Q2),
    .Q3(Q3),
    .Q4(Q4),
    .Q5(Q5),
    .Q6(Q6),
    .Q7(Q7),
    .Q8(Q8),
    .Q9(Q9),
    .RESET(RESET)
);
```
