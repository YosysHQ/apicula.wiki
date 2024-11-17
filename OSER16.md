# OSER16

## Ports

| Port | Size | Direction |
|------|------|-----------|
| D0 | 1 | input |
| D1 | 1 | input |
| D10 | 1 | input |
| D11 | 1 | input |
| D12 | 1 | input |
| D13 | 1 | input |
| D14 | 1 | input |
| D15 | 1 | input |
| D2 | 1 | input |
| D3 | 1 | input |
| D4 | 1 | input |
| D5 | 1 | input |
| D6 | 1 | input |
| D7 | 1 | input |
| D8 | 1 | input |
| D9 | 1 | input |
| FCLK | 1 | input |
| PCLK | 1 | input |
| Q | 1 | output |
| RESET | 1 | input |


## Parameters

| Parameter | Default Value |
|-----------|---------------|
| GSREN | false |
| LSREN | true |


## Verilog Instantiation
```verilog
OSER16 #(
    .GSREN(GSREN),
    .LSREN(LSREN)
) oser16_inst (
    .D0(D0),
    .D1(D1),
    .D10(D10),
    .D11(D11),
    .D12(D12),
    .D13(D13),
    .D14(D14),
    .D15(D15),
    .D2(D2),
    .D3(D3),
    .D4(D4),
    .D5(D5),
    .D6(D6),
    .D7(D7),
    .D8(D8),
    .D9(D9),
    .FCLK(FCLK),
    .PCLK(PCLK),
    .Q(Q),
    .RESET(RESET)
);
```
