This page documents all the parts required to follow our tutorial to build your own VI-odometry drone. 

| ID        | Name                          | Qty  | Description           | Where to buy  | Price (USD/item) |
| --------- |:------------------------------| ----:|:----------------------| :-----| -----:|
| 1         | Assmbled DJI M100 drone       |    1 | M100<sup>1</sup> | [webpage](http://store.dji.com/product/matrice-100) | 1979.4 |
| 2         | Intel ZR-300                  |    1 | Visual-inertial sensor | [webpage](https://click.intel.com/intelr-realsensetm-development-kit-featuring-the-zr300.html) | 289 |
| 3         | Intel NUC                     |    1 | Intel® NUC7I7BNH 3.5GHz i7-7567U | [webpage](http://www.intel.com/buy/us/en/product/components/intel-nuc7i7bnh-35ghz-i7-7567u-black-584527#where_to_buy) | 482 |
| 4         | SSD                           |    1 | 1TB | [webpage](https://www.amazon.com/Crucial-MX300-Internal-Solid-CT1050MX300SSD4/dp/B01L80DH1Y/ref=pd_sim_147_5/145-6159947-7596647?_encoding=UTF8&pd_rd_i=B01L80DH1Y&pd_rd_r=0X5M5BH8HH5C5PE6BE48&pd_rd_w=mHoDI&pd_rd_wg=45gdM&psc=1&refRID=0X5M5BH8HH5C5PE6BE48) | 279.99 |
| 5         | RAM                           |    1 | Crucial 16GB | [webpage](https://www.amazon.com/Crucial-PC3L-12800-204-Pin-SODIMM-CT2KIT102464BF160B/dp/B007B5S52C/ref=pd_sim_147_10?_encoding=UTF8&pd_rd_i=B007B5S52C&pd_rd_r=0X5M5BH8HH5C5PE6BE48&pd_rd_w=mHoDI&pd_rd_wg=45gdM&psc=1&refRID=0X5M5BH8HH5C5PE6BE48) | 103.5 |
| 6         | 6dbi antennas                 |    2 | Dual band (2.4GHz/5GHz) | [webpage](http://www.ebay.com/itm/3-x-6dBi-2-4GHz-5GHz-Dual-Band-WiFi-RP-SMA-Antennas-for-TP-Link-TL-WDN4800-/112236914189?hash=item1a21d7660d:g:qjwAAOSwo3pWfOfH) | 7.29 |
| 7         | Antenna socket                |    2 | RP-SMA female to MHF4 MHF 4 plug right angle 0.81mm Coax Pigtail cable IPX IPEX | [webpage](http://www.ebay.com/itm/181799534242) | 1.88 |
| 8         | Vibration absorber (dampers)  |    8 | right-aligned | [webpage](https://hobbyking.com/en_us/vibration-damping-ball-65g-bag-of-8.html?___store=en_us) | 1.18 |
| 9         | ZR-300 mount                  |    1 | Home-brewed ([drone mount](http://a360.co/2pL3Npm), [sensor mount](http://a360.co/2qJ8pcK)) |  | N/A |
| 10        | NUC case (inc. mount)         |    1 | [Home-brewed](http://a360.co/2pQR4Ry) - case body, top lid, and reset button |  | N/A |
| 11        | FTDI converter (TTL to USB)   |    1 | Explained in [DJI doc](https://developer.dji.com/onboard-sdk/documentation/hardware-setup/index.html) | [webpage](https://www.adafruit.com/product/284) | 14.75 |
| 12        | UART cable for M100           |    1 | Spare Part No.30 | [webpage](http://www.globe-flight.de/DJI-Matrice-100-M100-UART-Cable-PART30) | 5.47 |
| 13        | Power regulator for NUC       |    1 | Turnigy Multistar Twin Output 5/10 Amp (6-50V) SBEC For Lipoly | [webpage](https://hobbyking.com/en_us/turnigy-multistar-twin-output-5-10-amp-6-50v-sbec-for-lipoly.html) | 20.06 |
| 14        | Screws for mounting           |    4 | Head type: Socket Cap, Screw length (excluding head): 4mm, Head diameter: 4.5mm, Head height : 2.5mm, Thread diameter: 2.5mm, Thread pitch: 0.45mm, Allen Key size: 2mm | [webpage](http://www.ebay.com/itm/2-5mm-M2-5-A2-STAINLESS-ALLEN-BOLT-SOCKET-CAP-SCREW-HEX-HEAD-ALLEN-KEY-DIN-912-/321111192676) | 1 |
| 15        | Screws for sensor mounting    |    2 | Same as above except screw length (excluding head): 10mm | Same as above | 1 |
| 16        | Carbon fibre rod for GPS module |  1 | To avoid possible interference between onboard computer and GPS reception | [webpage](https://hobbyking.com/en_us/turnigy-h-a-l-carbon-fibre-rod-dia-5mm-x-300mm-2pcs.html?___store=en_us) | 3.06 |
| 17        | Screws for NUC case mounting    | 12 | M3*8 that comes with M100 |  | $1600 |
| 18        | Short USB Mini B cable        |    1 | ~10-15cm is suitable length | [webpage](https://www.adafruit.com/product/260) | $1600 |
| 19        | USB 3.0 cable for ZR-300      |    1 | Comes with ZR-300 sensor |  | N/A |
| 20        | Logitec Gamepad F710          |    1 | For manual piloting while performing system ID | [webpage](https://www.amazon.com/Logitech-940-000117-Gamepad-F710/dp/B0041RR0TW) | 39.99 |
| 21        | Power case                    |    1 | Home-brewed - [power box case](http://a360.co/2pJI1yN), [top lid](http://a360.co/2pJD9tx), [bottom fix](http://a360.co/2qgZznP) |  | N/A |
| 22        | NUC DC power connector        |    1 | Right angle, DC Power plug, Outer diameter: 5.5mm, Inner diameter: 2.5mm | [webpage](https://www.aliexpress.com/item/1pcs-5-5-2-5mm-90-Degrees-DC-Power-Plug-with-30cm-Cable-Black-Charging-Connector/32806839535.html?spm=2114.40010408.3.1.dHIxqZ) | 1.48 |
| 23        | XT30 power connector          |    1 | Comes with M100 |  | N/A |
| 24        | Screws for power box mounting |    2 | M3*12 |  | N/A |
| 25        | Screws for power box top lid mounting|   4 | M2.5*6 that comes with M100 |  | N/A |

**_Total cost_: USD 3233.57**

<sup>1</sup> Note that you can get 40% discount with developer registration that we have to create in order to activate DJI's Onboard SDK. Otherwise, we can't send commands to the N1 autopilot. Therefore, we list 40% discounted price in the part list.