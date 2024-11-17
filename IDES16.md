The Gowin IDES16 primitive is a deserializer that converts 1 bit serial input into 16 bits parallel output, providing data to FPGA logic at the same clock edge. It supports calibration (CALIB) to adjust the sequence of output data, shifting each pulse data by one bit. After 16 shifts, the output data is identical to the original data before the shift. The IDES16 primitive can be used with various Gowin devices and requires a clock signal that is an 18th frequency division of FCLK (i.e., PCLK = FCLK/18).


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
| Q10 | 1 | output |
| Q11 | 1 | output |
| Q12 | 1 | output |
| Q13 | 1 | output |
| Q14 | 1 | output |
| Q15 | 1 | output |
| Q2 | 1 | output |
| Q3 | 1 | output |
| Q4 | 1 | output |
| Q5 | 1 | output |
| Q6 | 1 | output |
| Q7 | 1 | output |
| Q8 | 1 | output |
| Q9 | 1 | output |
| RESET | 1 | input |


## Parameters

| Parameter | Default Value |
|-----------|---------------|
| GSREN | false |
| LSREN | true |


## Verilog Instantiation
```verilog
IDES16 #(
    .GSREN(GSREN),
    .LSREN(LSREN)
) ides16_inst (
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
    .Q14(Q14),
    .Q15(Q15),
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
