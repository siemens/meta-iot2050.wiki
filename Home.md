# **Welcome to the meta-iot2050 Wiki**

## **Device Variants (PGx) and Functional States (FS)**

Please refer to https://support.industry.siemens.com/forum/de/en/posts/overview-about-fs-states-of-iot2050/273280/?page=0&pageSize=10.

TL;DR:

- PG1:
  - Basic: FS:01
  - Advanced: FS:01, FS:02, FS:03
- PG2:
  - Basic: FS:02, FS:03
  - Advanced: FS:04, FS:05

## **List of tested devices:**

The following tables show the out-of-the-box support of different extensions modules for the IOT2050. 

- [Support of mPCIe cards](#support-of-mcpie)
- [Support of USB](#support-of-USB)

The chance is high that devices which are working on PG1 and marked as "not tested" for PG2, are also working on PG2.

**ℹ️ Note**:  
*Recent Quectel firmware/hardware changes have created incompatibilities with ModemManager, causing previously supported Quectel cards to no longer work properly with IOT2050 when using the default ModemManager. For optimal compatibility, consider using QConnect Manager or verify specific firmware versions compatible with ModemManager before deployment. Quectel recommends using their proprietary QConnect Manager instead of ModemManager for their cellular modules. Consult Quectel's documentation for detailed compatibility information.*


### Support of mPCIe cards

| Functionality | Device                | PG1        | PG2        |
| ------------- | --------------------- | ---------- | ---------- |
| 3G/4G         | Huawei 909S-120 V2    | &#10003;   | &#10003;   |
| 3G/4G         | Huawei ME909s-120     | &#10003;   | not tested |
| 3G/4G         | Huawei ME909S-821     | &#10003;   | &#10003;   |
| 3G/4G         | Qualcomm MC7304       | &#10003;   | &#10003;   |
| 3G/4G         | Quectel EC20          | &#10003;   | &#10003;   |
| 3G/4G         | Quectel EG25-G        | &#10003;   | &#10003;   |
| 3G/4G         | Sierra MC7430         | not tested | X          |
| 3G/4G         | Simcom SIM7600E-H     | &#10003;   | not tested |
| 3G/4G         | Simcom SIM7600G-H R2  | &#10003;   | not tested |
| 3G/4G         | Simcom SIM7600SA-H    | &#10003;   | not tested |
| 3G/4G         | Telit HE910-D         | &#10003;   | &#10003;   |
| 3G/4G         | Telit LE910C1-WWX     | X          | not tested |
| 3G/4G         | Telit LE910C4-EU      | X          | not tested |
| 3G/4G         | Telit LE910C4-WWX     | X          | &#10003;   |
| 3G/4G         | Telit LE910-EU V2     | &#10003;   | not tested |
| 3G/4G         | Telit LE910-NA1       | &#10003;   | not tested |
| 3G/4G         | Telit LE910C4-NF      | not tested | &#10003;   |
| 3G/4G         | Telit LE910C4-CN      | not tested | &#10003;   |
| 3G/4G         | FIBOCOM L610-CN-62    | not tested | &#10003;   |
| 3G/4G         | ZTE FDD LTE ME3760 V2 | X          | not tested |
| WIFI          | Atheros AR9462        | &#10003;   | &#10003;   |
| WIFI          | BCM4329 (Chipset)     | &#10003;   | &#10003;   |
| WIFI          | BCM9432 (Chipset)     | &#10003;   | &#10003;   |
| WIFI          | Intel AC6235          | &#10003;   | &#10003;   |
| WIFI          | Intel AC7260          | &#10003;   | &#10003;   |
| WIFI          | Intel AC9260 NGW M.2  | X          | &#10003;   |
| WIFI          | Intel AX200 NGW M.2   | not tested | &#10003;   |
| WIFI          | Intel AX210 NGW M.2   | not tested | X          |
| WIFI          | Intel N135            | &#10003;   | &#10003;   |

### Support of M.2 cards
| Functionality | Device                              | Device ID  | key        | M2         |
| ------------- | ----------------------------------- | ---------- | ---------- | ---------- |
| 5G            | Quectel RM500Q-CN                   | 2c7c:0800  | M.2-B key  | &#10003;   |
| 5G            | Quectel RM500Q-GL                   | 2c7c:0800  | M.2-B key  | &#10003;   |
| 5G            | Telit FN990A28                      |            | M.2-B key  | &#10003;   |
| 4G            | Huawei ME936                        |            | M.2-B key  | &#10003;   |
| SSD           | Western Digital SN520 NVME          |            | M.2-B key  | &#10003;   |
| SSD           | ThinkLife ST8000 NVME M.2 2242 256G |            | M.2-B key  | &#10003;   |
| WIFI&BT       | Intel AX200                         | 8087:0029  | M.2-E key  | &#10003;   |

### Support of USB

| Device ID | Functionality  | Device                | PG1        | PG2        |
| --------- | -------------- | --------------------- | ---------- | ---------- |
|           | USB Adapter    | USB -> RJ45 adapter   | not tested | &#10003;   |
| 0403:6015 | USB Adapter    | USB -> RS232 adapter  | &#10003;   | &#10003;   |
| 0a12:0001 | USB BT         | CSR4.0 CSR8510        | &#10003;   | &#10003;   |
|           | USB BT         | CSR4.0 Dongle         | not tested | &#10003;   |
|           | USB BT         | ORICO BT4.0           | &#10003;   | not tested |
|           | USB BT         | ORICO BTA-403         | &#10003;   | not tested |
| 0a12:0001 | USB BT         | ORICO CSR8510         | &#10003;   | &#10003;   |
| 0a12:0001 | USB BT         | SAMZHE SZ-666 CSR8510 | &#10003;   | &#10003;   |
|           | USB CD/DVD     | ASUS SDR-08B1-U       | &#10003;   | &#10003;   |
| 047f:c025 | USB Sound Card | Plantronics 300DA     | &#10003;   | &#10003;   |
| 148f:5572 | USB WIFI       | ASHATA TX N600        | &#10003;   | &#10003;   |
| 2001:331b | USB WIFI       | D-Link DWA-121        | X          | X          |
| 7392:7811 | USB WIFI       | Edimax EW-7811UN V1   | &#10003;   | &#10003;   |
|           | USB WIFI       | Edimax EW-7811UN V2   | X          | X          |
|           | USB WIFI       | Edup EP-MS1558        | &#10003;   | &#10003;   |
|           | USB WIFI       | Edup EP-N8508GS       | &#10003;   | &#10003;   |
| 148f:5572 | USB WIFI       | Medion VEZZY200       | &#10003;   | &#10003;   |
| 148f:5572 | USB WIFI       | RALINK RT5572 (chip)  | &#10003;   | &#10003;   |

## Support for the Hailo8 AI Card

The full stack of the Hailo8 AI Card has been tested and is supported
on meta-iot2050. All features work well, including Python applications,
C++ applications, and Tappas applications with GStreamer. This makes it
an excellent choice for any AI practices you may have.

For more details, please refer to the
[meta-hailo README](https://github.com/siemens/meta-iot2050/blob/master/meta-hailo/README.md).
