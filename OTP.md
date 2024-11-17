# OTP

## Ports

| Port | Size | Direction |
|------|------|-----------|
| CLK | 1 | input |
| DOUT | 1 | output |
| READ | 1 | input |
| SHIFT | 1 | input |


## Parameters

| Parameter | Default Value |
|-----------|---------------|
| MODE | 1 (0b01) |


## Verilog Instantiation
```verilog
OTP #(
    .MODE(MODE)
) otp_inst (
    .CLK(CLK),
    .DOUT(DOUT),
    .READ(READ),
    .SHIFT(SHIFT)
);
```
