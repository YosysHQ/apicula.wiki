


This device is not yet supported in Apicula
## Ports

| Port | Size | Direction |
|------|------|-----------|
| OEN | 1 | input |


## Parameters

| Parameter | Default Value |
|-----------|---------------|
| OEN\_BANK | 0  |


## Verilog Instantiation
```verilog
TLVDS_OEN_BK #(
    .OEN_BANK(OEN_BANK)
) tlvds_oen_bk_inst (
    .OEN(OEN)
);
```
