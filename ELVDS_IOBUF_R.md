The Gowin ELVDS\_IOBUF\_R primitive is an emulated LVDS bidirectional buffer with dynamic ODT (On-Chip Driver) functionality. It supports data transmission over differential signals, as indicated by its port diagram which shows input/output (IOB), output (O), enable (OEN), and other control signals.


This device is not yet supported in Apicula
## Ports

| Port | Size | Direction |
|------|------|-----------|
| I | 1 | input |
| IO | 1 | inout |
| IOB | 1 | inout |
| O | 1 | output |
| OEN | 1 | input |
| RTEN | 1 | input |


## Verilog Instantiation
```verilog
ELVDS_IOBUF_R elvds_iobuf_r_inst (
    .I(I),
    .IO(IO),
    .IOB(IOB),
    .O(O),
    .OEN(OEN),
    .RTEN(RTEN)
);
```
