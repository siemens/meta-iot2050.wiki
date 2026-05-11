# Preface
The SIMATIC IOT2050 IoT gateway by Siemens is a versatile and smart solution designed to make any plant, whether new or existing, ready for the Industrial Internet of Things (IIoT). For more product information, please visit: [Siemens Global](https://www.siemens.com/global/en/products/automation/industrial-computing/iot-gateways/simatic-iot2050.html)

# Scope of validity
Below products are intended for use with images built from this GitHub repository：
Model Name | Article number | Technical specifications | Photos, symbol, CAx dates
-- | --| -- | --
IOT2050 Basic | 6ES7647-0BA00-0YA2 | [SiePortal](https://support.industry.siemens.com/cs/us/en/pv/6ES7647-0BA00-0YA2/td?dl=en) | [Siemens Industry Image Database](https://www.automation.siemens.com/bilddb/index.aspx?view=Search&mlfb=6ES7647-0BA00-0YA2&gridview=view1)
IOT2050 Advance | 6ES7647-0BA00-1YA2 | [SiePortal](https://support.industry.siemens.com/cs/us/en/pv/6ES7647-0BA00-1YA2/td?dl=en) | [Siemens Industry Image Database](https://www.automation.siemens.com/bilddb/index.aspx?view=Search&mlfb=6ES7647-0BA00-1YA2&gridview=view1)
IOT2050 M.2 | 6ES7647-0BB00-1YA2 | [SiePortal](https://support.industry.siemens.com/cs/us/en/pv/6ES7647-0BB00-1YA2/td?dl=en) | [Siemens Industry Image Database](https://www.automation.siemens.com/bilddb/index.aspx?view=Search&mlfb=6ES7647-0BB00-1YA2&gridview=view1)
IOT2050 SM | 6ES7647-0CA00-1AA2 | [SiePortal](https://support.industry.siemens.com/cs/us/en/pv/6ES7647-0CA00-1AA2/td?dl=en) | [Siemens Industry Image Database](https://www.automation.siemens.com/bilddb/index.aspx?view=Search&mlfb=6ES7647-0CA00-1AA2&gridview=view1)

We recommend using the released versions with V-Tags rather than the master branch, as only the tagged releases have undergone comprehensive system testing.
* For more IoT2050 devices technical details, please refer to [IoT2050 Operating Instructions](https://support.industry.siemens.com/cs/us/en/view/109974073)
* If you need more official technical support from Siemens, please visit  [SiePortal IoT2050 Forum](https://sieportal.siemens.com/en-us/support/forum/topics/309?cl=en)
* If you want to purchase IoT2050, please visit  [Siemens Industrial Mall](https://sieportal.siemens.com/en-us/products-services/10373416?tree=CatalogTree)
, contact Siemens sales & partners. 中国用户也可访问 [西门子官方商城](https://mall.siemens.com.cn/pcweb/listSearch?frontCategoryUuid=c0c666a56ec74a77abc6d1ad0d9f94cc&lvUuid1=8714645080b64156be820f889ae8ca45&lvUuid2=d2495c03037f4036979fcc220d7ab086)

## [IoT2050 Quick Install Guide](https://cache.industry.siemens.com/dl/dl-media/251/109963251/att_1295774/s1/IOT2050_HTML_QIG_V2.0/start.html?lang=en#/)

## [IoT2050 Operating Instructions](https://support.industry.siemens.com/cs/de/en/view/109974073)

## [IoT2050 Secure Boot Operating Instructions](https://support.industry.siemens.com/cs/de/en/view/109963260)

## Where to find IoT2050 introduction and learning videos? 

Below is videos list from Siemens 1847, but only available in Chinese, and registration is requested.
* [西门子1847工业学习平台](https://1847.siemens.com.cn/search/index?keyword=Iot2050)

## SIMATIC IOT2050 – Getting Started (Based on V1.6)

### Purpose

This is a basic guidance for first-time users of **SIMATIC IOT2050**.

It describes the recommended initial steps to prepare the system image, boot the device, establish network access, and perform a firmware update.  
The instructions are based on the **V1.6 example image**, which is intended for evaluation and initial setup.

For detailed operating instructions and hardware specifications, refer to the official product manual:  
https://support.industry.siemens.com/cs/ww/en/view/109974073

---

### 1. Prerequisites

Before you begin, ensure that the following components are available:

- SIMATIC IOT2050 device
- SD card (recommended capacity ≥ 8 GB)
- Windows PC
- SD card reader
- Win32DiskImager tool
- Ethernet cable
- SSH client (for example, PuTTY or OpenSSH)

---

### 2. Preparing the Example Image (V1.6)

1. Download the latest SIMATIC IOT2050 example image from:  
   https://support.industry.siemens.com/cs/th/en/view/109741799

2. Extract the downloaded package to obtain the `.img` image file.

3. Insert the SD card into the Windows PC.

4. Start **Win32DiskImager** and perform the following steps:
   - Select the extracted image file
   - Select the correct SD card drive letter
   - Click **Write** to flash the image to the SD card

> **Note**
> - All existing data on the SD card will be deleted.
> - Do not interrupt the writing process or remove the SD card until completion.

---

### 3. First Boot (SD Card)

1. Power off the IOT2050 device.
2. Insert the prepared SD card.
3. Power on the device.

The system boots automatically from the SD card using the V1.6 image.

---

### 4. Network and Access

After the device has booted successfully, access is provided via the Ethernet interface.

#### 4.1 Default Network Settings

- Default IP address (first Ethernet interface): 192.168.200.1
- Default login credentials:
- Username: root
- Password: root

#### 4.2 Recommended PC Network Configuration

It is recommended to configure the engineering PC as follows:

- IP address: `192.168.200.x` (for example, `192.168.200.100`)
- Subnet mask: `255.255.255.0`

---

### 5. Access via SSH

Connect to the device using an SSH client (port 22):

```bash
ssh root@192.168.200.1
````

When connecting for the first time, confirm the host fingerprint.

After successful authentication, the Linux command-line interface is available.

***

### 6. Firmware Update

The firmware of SIMATIC IOT2050 can be updated using the command-line interface.

```bash
iot2050-firmware-update /usr/share/iot2050/fwu/IOT2050-FW-Update-PKG-V01.06.03-0-g55362c6.tar.xz
```

The update package is included in the system image.

> **Important**
>
> *   Do not power off or reboot the device during the update.
> *   Interrupting the update may result in an unusable system.

***

### 7. Completion and Verification

During the firmware update, the system executes the required steps automatically.

After completion, a success message is displayed.  
Depending on the firmware version, a manual reboot may be required.

***

### 8. Next Steps

After the initial setup is completed, the following actions may be considered:

*   Verify system and firmware versions
*   Adjust network configuration
*   Harden SSH access
*   Deploy applications or containers
*   Migrate the system to another storage device (for example, eMMC, if supported)

For further information, refer to the official SIMATIC IOT2050 documentation:  
<https://support.industry.siemens.com/cs/ww/en/view/109974073>


---

## Why does the IoT2050 Example Image prohibit "pip install"?
The IoT2050 Example Image is developed based on Debian Linux. pip is not pre-integrated in the Example Image. If users manually install pip and execute pip install, they will encounter an error message. The core message is:

```bash
error: externally-managed-environment
hint: See PEP 668
```

The reason behind this is since Debian 12(with Python 3.11+):
- System Python = critical OS component
- If pip arbitrarily writes to /usr/lib/python3.x  → it may break apt, system tools, and upgrade paths

So Debian directly blocks:

- pip install xxx
- pip3 install xxx

Only two methods are allowed:

- apt install python3-xxx (xxx refers to official Debian packages)
- python3 -m venv (recommended)

IoT2050 fully adopts this Debian strategy.