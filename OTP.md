The OTP (One Time Programming) primitive, also known as 8.9 OTP, is a device that stores chip product information in a factory area, which can be read using this primitive. This means that once programmed with specific data, the OTP device cannot be modified or updated afterwards. The OTP primitive is supported for various Gowin devices, including the Arora family, and is typically used when the Configuration - Bitstream background programming is set to I2C/JTAG/SSPI/QSSPI or OFF with SPI Nor Flash Interface IP in use.


This device is not yet supported in Apicula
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
