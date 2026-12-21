# Colorlight-FPGA-Projects
* [Colorlight i9-v7.3](#colorlight-i9-v73)
* [Ext Board](#ext-board)
* [Component](#component)
    * [Jtag](#jtag)
    * [Clock](#clock)
    * [LED](#led)
    * [SPI-Flash](#spi-flash-u31)
    * [DDR2 SODIMM 200P](#ddr2-sodimm-200p)
    * [SDRAM](#sdram-u18)
    * [ETH-PHY0](#eth-phy0-u28)
    * [ETH-PHY1](#eth-phy1-u29)
* [How to Buy](#how-to-buy)
* [Reference](#reference)

## Colorlight i9-v7.3
![top](https://github.com/wuxx/Colorlight-FPGA-Projects/blob/master/doc/i9-v7.3-top.jpg)
![bottom](https://github.com/wuxx/Colorlight-FPGA-Projects/blob/master/doc/i9-v7.3-bottom.jpg)
## Ext-Board
![ext-board](https://github.com/wuxx/Colorlight-FPGA-Projects/blob/master/doc/i9-v7.3-2.jpg)
![ext-board-pinout](https://github.com/wuxx/Colorlight-FPGA-Projects/blob/master/doc/i9-v7.3-extboard-pinout.png)

### Component
- FPGA  
LFE5U-25F-6BG256C
- SDRAM  
M12L64322A 8MB SDRAM (512K x 32 Bit x 4 Banks)
- SPI Flash  
W25Q64JVSIQ 8MB
- Ethernet PHY  
1Gb Ethernet PHY Broadcom B50612D x 2

### JTAG
| Pin | Function |
|-----|----------|
| TODO | TCK      |
| TODO | TMS      |
| TODO | TDI      |
| TODO | TDO      |

### Clock
A 25Mhz clock is connected to FPGA with pin P6

### LED
| Pin | Function |
|-----|----------|
| L2  | P11      |

### SPI-FLASH (U31)
| Pin | Function |
|-----|----------|
| TODO  | CS       |
| TODO  | MISO     |
| TODO  | MOSI     |
| TODO  | SCK      |


### DDR2-SODIMM-200P
| Function | Top-Pin | Bot-Pin | Function |
|----------|---------|---------|----------|
|   GND    |    1    |    2    |   5V     |
|   GND    |    3    |    4    |   5V     |
|   GND    |    5    |    6    |   5V     |
|   GND    |    7    |    8    |   5V     |
|   GND    |    9    |    10   |   5V     |
|   GND    |    11   |    12   |   5V     |
|   NC     |    13   |    14   |   NC     |
|   ETH1_1P|    15   |    16   |   ETH2_1P|
|   ETH1_1N|    17   |    18   |   ETH2_1N|
|   NC     |    19   |    20   |   NC     |
|   ETH1_2N|    21   |    22   |   ETH2_2N|
|   ETH1_2P|    23   |    24   |   ETH2_2P|
|   NC     |    25   |    26   |   NC     |
|   ETH1_3P|    27   |    28   |   ETH2_3P|
|   ETH1_3N|    29   |    30   |   ETH2_3N|
|   NC     |    31   |    32   |   NC     |
|   ETH1_4N|    33   |    34   |   ETH2_4N|
|   ETH1_4P|    35   |    36   |   ETH2_4P|
|   NC     |    37   |    38   |   NC     |
|   GND    |    39   |    40   |   GND    |
|          |         |         |          |
|          |         |         |          |
|   P11     |    41   |    42   |   T6      |
|   TODO    |    43   |    44   |   R6      |
|   TODO    |    45   |    46   |   R7      |
|   TODO    |    47   |    48   |   M7      |
|   K14     |    49   |    50   |   N7      |
|   B16     |    51   |    52   |   P7      |
|   TODO    |    53   |    54   |   T4      |
|   TODO    |    55   |    56   |   TODO    |
|   N12     |    57   |    58   |   R5      |
|   T13     |    59   |    60   |   P4      |
|   N14     |    61   |    62   |   R8      |
|   M14     |    63   |    64   |   R3      |
|   P15     |    65   |    66   |   M9      |
|   P12     |    67   |    68   |   M8      |
|   M11     |    69   |    70   |   R2      |
|   N11     |    71   |    72   |   N4      |
|   T15     |    73   |    74   |   M4      |
|   P16     |    75   |    76   |   N3      |
|   L14     |    77   |    78   |   R16     |
|   L12     |    79   |    80   |   E16     |
|   L16     |    81   |    82   |   J14     |
|   L13     |    83   |    84   |   F15     |
|   K15     |    85   |    86   |   G12     |
|   J15     |    87   |    88   |   G13     |
|   K16     |    89   |    90   |   E15     |
|   J16     |    91   |    92   |   F12     |
|   H15     |    93   |    94   |   F14     |
|   J12     |    95   |    96   |   F13     |
|   G16     |    97   |    98   |   E14     |
|   J13     |    99   |    100  |   D16     |
|   H13     |    101  |    102  |   D14     |
|   H12     |    103  |    104  |   C14     |
|   TODO    |    105  |    106  |   TODO    |
|   TODO    |    107  |    108  |   TODO    |
|   H14     |    109  |    110  |   C15     |
|   G14     |    111  |    112  |   C16     |
|   G15     |    113  |    114  |   B15     |
|   F16     |    115  |    116  |   H2      |
|   A15     |    117  |    118  |   E12     |
|   A14     |    119  |    120  |   E1      |
|   E13     |    121  |    122  |   A3      |
|   B14     |    123  |    124  |   F2      |
|   C13     |    125  |    126  |   G5      |
|   A13     |    127  |    128  |   D1      |
|   F5      |    129  |    130  |   L2      |
|   C1      |    131  |    132  |   J2      |
|   C2      |    133  |    134  |   J1      |
|   F4      |    135  |    136  |   K3      |
|   G4      |    137  |    138  |   G1      |
|   E3      |    139  |    140  |   TODO    |
|   H3      |    141  |    142  |   TODO    |
|   G2      |    143  |    144  |   K5      |
|   H5      |    145  |    146  |   L5      |
|   J4      |    147  |    148  |   P1      |
|   H4      |    149  |    150  |   R3      |
|   K2      |    151  |    152  |   F3      |
|   J5      |    153  |    154  |   F1      |
|   K1      |    155  |    156  |   G3      |
|   TODO    |    157  |    158  |   TODO    |
|   TODO    |    159  |    160  |   TODO    |
|   TODO    |    161  |    162  |   TODO    |
|   TODO    |    163  |    164  |   TODO    |
|   TODO    |    165  |    166  |   TODO    |
|   TODO    |    167  |    168  |   TODO    |
|   TODO    |    169  |    170  |   TODO    |
|   TODO    |    171  |    172  |   TODO    |
|   TODO    |    173  |    174  |   TODO    |
|   TODO    |    175  |    176  |   TODO    |
|   TODO    |    177  |    178  |   TODO    |
|   TODO    |    179  |    180  |   TODO    |
|   TODO    |    181  |    182  |   TODO    |
|   TODO    |    183  |    184  |   TODO    |
|   TODO    |    185  |    186  |   TODO    |
|   TODO    |    187  |    188  |   TODO    |
|   TODO    |    189  |    190  |   TODO    |
|   TODO    |    191  |    192  |   TODO    |
|   TODO    |    193  |    194  |   TODO    |
|   TODO    |    195  |    196  |   TODO    |
|   TODO    |    197  |    198  |   TODO    |
|   TODO    |    199  |    200  |   TODO    |

### SDRAM (U18)
| Pin | Function |
|-----|----------|
| TODO | CLK      |
| TODO | CKE      |
| TODO | CS       |
| TODO | RAS      |
| TODO | CAS      |
| TODO | WE       |
| TODO | DQM0     |
| TODO | DQM1     |
| TODO | DQM2     |
| TODO | DQM3     |
| TODO | BA0      |
| TODO | BA       |
| TODO | A0       |
| TODO | A1       |
| TODO | A2       |
| TODO | A3       |
| TODO | A4       |
| TODO | A5       |
| TODO | A6       |
| TODO | A7       |
| TODO | A8       |
| TODO | A9       |
| TODO | A10      |
| TODO | DQ0      |
| TODO | DQ1      |
| TODO | DQ2      |
| TODO | DQ3      |
| TODO | DQ4      |
| TODO | DQ5      |
| TODO | DQ6      |
| TODO | DQ7      |
| TODO | DQ8      |
| TODO | DQ9      |
| TODO | DQ10     |
| TODO | DQ11     |
| TODO | DQ12     |
| TODO | DQ13     |
| TODO | DQ14     |
| TODO | DQ15     |
| TODO | DQ16     |
| TODO | DQ17     |
| TODO | DQ18     |
| TODO | DQ19     |
| TODO | DQ20     |
| TODO | DQ21     |
| TODO | DQ22     |
| TODO | DQ23     |
| TODO | DQ24     |
| TODO | DQ25     |
| TODO | DQ26     |
| TODO | DQ27     |
| TODO | DQ28     |
| TODO | DQ29     |
| TODO | DQ30     |
| TODO | DQ31     |

### ETH-PHY0 (U29)
| Pin   | Function |
|-------|----------|
| TODO   |   MDC    |
| TODO   |   MDIO   |
| TODO   |   RESET  |
| TODO   |   GTXCLK |
| TODO   |   TXD[0] |
| TODO   |   TXD[1] |
| TODO   |   TXD[2] |
| TODO   |   TXD[3] |
| TODO   |   TX_EN  |
| TODO   |   RXC    |
| TODO   |   RXD[0] |
| TODO   |   RXD[1] |
| TODO   |   RXD[2] |
| TODO   |   RXD[3] |
| TODO   |   RX_DV  |

### ETH-PHY1 (U30)
| Pin   | Function |
|-------|----------|
| TODO    |   MDC    |
| TODO    |   MDIO   |
| TODO    |   RESET  |
| TODO    |   GTXCLK |
| TODO    |   TXD[0] |
| TODO    |   TXD[1] |
| TODO    |   TXD[2] |
| TODO    |   TXD[3] |
| TODO    |   TX_EN  |
| TODO    |   RXC    |
| TODO    |   RXD[0] |
| TODO    |   RXD[1] |
| TODO    |   RXD[2] |
| TODO    |   RXD[3] |
| TODO    |   RX_DV  |

## How to Buy
you can buy Colorlight i5, i9 and 5A-75B on our aliexpress store  
[Colorlight i5 & i9](https://www.aliexpress.com/item/1005001686186007.html?spm=2114.12010615.8148356.1.3e035362vDqWtV)  
[Colorlight 5A-75B](https://www.aliexpress.com/item/1005001686175194.html?spm=2114.12010615.8148356.3.3e035362B6o2DO)  
## reference

- chubby75  
[https://github.com/q3k/chubby75](https://github.com/q3k/chubby75)
- Colorlight-5A-75B  
[https://github.com/kholia/Colorlight-5A-75B](https://github.com/kholia/Colorlight-5A-75B)
- colorlight-i5-tips by kazkojima  
[https://github.com/kazkojima/colorlight-i5-tips](https://github.com/kazkojima/colorlight-i5-tips)
- ulx3s_examples by lawrie  
[https://github.com/lawrie/ulx3s_examples](https://github.com/lawrie/ulx3s_examples)
- ULX3S-Blinky by DoctorWkt  
[https://github.com/DoctorWkt/ULX3S-Blinky](https://github.com/DoctorWkt/ULX3S-Blinky.git)
- litex without dram  
[https://github.com/wuxx/litexOnColorlightLab004](https://github.com/wuxx/litexOnColorlightLab004)
- litex with dram  
[https://github.com/ghent360/riscvOnColorlight-5A-75B](https://github.com/ghent360/riscvOnColorlight-5A-75B)
- litex with ethernet  
[https://github.com/enjoy-digital/colorlite](https://github.com/enjoy-digital/colorlite)
- supported in IceStudio and Apio
[https://github.com/benitoss/ColorLight_FPGA_boards](https://github.com/benitoss/ColorLight_FPGA_boards)
