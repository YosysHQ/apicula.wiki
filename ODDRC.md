# ODDRC

## Ports

| Port | Size | Direction |
|------|------|-----------|
| CLEAR | 1 | input |
| CLK | 1 | input |
| D0 | 1 | input |
| D1 | 1 | input |
| Q0 | 1 | output |
| Q1 | 1 | output |
| TX | 1 | input |


## Parameters

| Parameter | Default Value |
|-----------|---------------|
| INIT | 0 (0b00000000000000000000000000000000) |
| TXCLK\_POL | 0 (0b00000000000000000000000000000000) |


## Verilog Instantiation
```verilog
ODDRC #(
    .INIT(INIT),
    .TXCLK_POL(TXCLK_POL)
) oddrc_inst (
    .CLEAR(CLEAR),
    .CLK(CLK),
    .D0(D0),
    .D1(D1),
    .Q0(Q0),
    .Q1(Q1),
    .TX(TX)
);
```
