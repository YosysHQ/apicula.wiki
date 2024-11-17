# IDES16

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
