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