The OSER10 primitive is a 10-to-1 serializer that converts 10 bits of parallel data into 1 bit of serial output. It uses a primary clock (PCLK) which is typically obtained by dividing the high-speed clock (FCLK) frequency by 15, and it has inputs for the 10-bit parallel data, FCLK, PCLK, and an asynchronous reset signal. The primitive also has a single output, Q, which represents the serial output of the converted data.


This device is supported in Apicula.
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
OSER10 #(
    .GSREN(GSREN),
    .LSREN(LSREN)
) oser10_inst (
    .D0(D0),
    .D1(D1),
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
