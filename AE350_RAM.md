


This device is not yet supported in Apicula
## Ports

| Port | Size | Direction |
|------|------|-----------|
| AHB\_CE | 1 | input |
| AHB\_CLK | 1 | input |
| APB\_CLK | 1 | input |
| AXI\_CE | 1 | input |
| CORE\_CE | 1 | input |
| CORE\_CLK | 1 | input |
| EMA | 3 | input |
| EMAS | 1 | input |
| EMAW | 2 | input |
| EXTM\_HADDR | 32 | input |
| EXTM\_HBURST | 3 | input |
| EXTM\_HPROT | 4 | input |
| EXTM\_HRDATA | 64 | output |
| EXTM\_HREADY | 1 | input |
| EXTM\_HREADYOUT | 1 | output |
| EXTM\_HRESP | 1 | output |
| EXTM\_HSEL | 1 | input |
| EXTM\_HSIZE | 3 | input |
| EXTM\_HTRANS | 2 | input |
| EXTM\_HWDATA | 64 | input |
| EXTM\_HWRITE | 1 | input |
| HW\_RSTN | 1 | input |
| POR\_N | 1 | input |
| RET1N | 1 | input |
| RET2N | 1 | input |
| RTC\_CLK | 1 | input |


## Verilog Instantiation
```verilog
AE350_RAM ae350_ram_inst (
    .AHB_CE(AHB_CE),
    .AHB_CLK(AHB_CLK),
    .APB_CLK(APB_CLK),
    .AXI_CE(AXI_CE),
    .CORE_CE(CORE_CE),
    .CORE_CLK(CORE_CLK),
    .EMA(EMA),
    .EMAS(EMAS),
    .EMAW(EMAW),
    .EXTM_HADDR(EXTM_HADDR),
    .EXTM_HBURST(EXTM_HBURST),
    .EXTM_HPROT(EXTM_HPROT),
    .EXTM_HRDATA(EXTM_HRDATA),
    .EXTM_HREADY(EXTM_HREADY),
    .EXTM_HREADYOUT(EXTM_HREADYOUT),
    .EXTM_HRESP(EXTM_HRESP),
    .EXTM_HSEL(EXTM_HSEL),
    .EXTM_HSIZE(EXTM_HSIZE),
    .EXTM_HTRANS(EXTM_HTRANS),
    .EXTM_HWDATA(EXTM_HWDATA),
    .EXTM_HWRITE(EXTM_HWRITE),
    .HW_RSTN(HW_RSTN),
    .POR_N(POR_N),
    .RET1N(RET1N),
    .RET2N(RET2N),
    .RTC_CLK(RTC_CLK)
);
```
