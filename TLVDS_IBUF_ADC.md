The Gowin TLVDS\_IBUF\_ADC primitive is a true LVDS (Low Voltage Differential Signaling) input buffer used in conjunction with an ADC (Analog-to-Digital Converter) module. It is designed to implement ADC dynamic voltage source selection, with inputs for differential signals A and B, as well as a dynamic enable signal. The primitive takes these inputs and provides a output that can be used by the ADC module.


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
