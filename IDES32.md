The 1-to-32 Deserializer (IDES32) primitive realizes a 1:32 serial-to-parallel conversion, where a single bit of serial input is converted into 32 bits of parallel output. The output data is provided to FPGA logic at the same clock edge, and CALIB allows for adjusting the sequence of output data. The data is shifted one bit per pulse, with the final output being the same as the initial input after thirty-two shifts.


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
| Q14 | 1 | output |
| Q15 | 1 | output |
| Q16 | 1 | output |
| Q17 | 1 | output |
| Q18 | 1 | output |
| Q19 | 1 | output |
| Q2 | 1 | output |
| Q20 | 1 | output |
| Q21 | 1 | output |
| Q22 | 1 | output |
| Q23 | 1 | output |
| Q24 | 1 | output |
| Q25 | 1 | output |
| Q26 | 1 | output |
| Q27 | 1 | output |
| Q28 | 1 | output |
| Q29 | 1 | output |
| Q3 | 1 | output |
| Q30 | 1 | output |
| Q31 | 1 | output |
| Q4 | 1 | output |
| Q5 | 1 | output |
| Q6 | 1 | output |
| Q7 | 1 | output |
| Q8 | 1 | output |
| Q9 | 1 | output |
| RESET | 1 | input |


## Verilog Instantiation
```verilog
IDES32 ides32_inst (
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
    .Q16(Q16),
    .Q17(Q17),
    .Q18(Q18),
    .Q19(Q19),
    .Q2(Q2),
    .Q20(Q20),
    .Q21(Q21),
    .Q22(Q22),
    .Q23(Q23),
    .Q24(Q24),
    .Q25(Q25),
    .Q26(Q26),
    .Q27(Q27),
    .Q28(Q28),
    .Q29(Q29),
    .Q3(Q3),
    .Q30(Q30),
    .Q31(Q31),
    .Q4(Q4),
    .Q5(Q5),
    .Q6(Q6),
    .Q7(Q7),
    .Q8(Q8),
    .Q9(Q9),
    .RESET(RESET)
);
```
