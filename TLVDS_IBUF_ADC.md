The TLVDS\_IBUF\_ADC primitive is a true LVDS input buffer used in conjunction with the ADC module to implement the ADC dynamic voltage source selection. It takes three inputs: I (input differential signal A), IB (input differential signal B), and ADCEN (ADC dynamic enable signal). The output of this primitive is not specified, so it can be inferred that it only acts as an input buffer, possibly for the ADC module to process the TLVDS signals.


This device is not yet supported in Apicula
## Ports

| Port | Size | Direction |
|------|------|-----------|
| ADCEN | 1 | input |
| I | 1 | input |
| IB | 1 | input |


## Verilog Instantiation
```verilog
TLVDS_IBUF_ADC tlvds_ibuf_adc_inst (
    .ADCEN(ADCEN),
    .I(I),
    .IB(IB)
);
```
