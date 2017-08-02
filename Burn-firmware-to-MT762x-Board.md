# Burn firmware

## There are two methods to burn firmware

* to use web UI - the way is recommended.
* to use tftpd tool.

## Overview

![](https://github.com/RAKWireless/wiscore/raw/master/img/wiscore_overview.png)

![](https://github.com/RAKWireless/wiscore/raw/master/img/wisap_overview.png)

This guide provides step-by-step instructions for burn firmware to mt7628/88 board.

## Upgrade to use web UI

### Requirements

1. **Module**: a mt7628/88 board 
- [WisAp Board](https://www.aliexpress.com/store/product/WisAP-MT7628-open-source-hardware-routing-gateway-Openwrt-Arduino-intelligent-speech-recognition-module/2805180_32791851425.html?spm=2114.12010612.0.0.5249afebZoWNAn).
- [WisCore Board](https://www.aliexpress.com/store/product/WisCore-Open-Source-Hardware-Module-built-in-Amazon-Alexa-Voice-Service-function-Compatible-with-Raspberry-Pi/2805180_32811396241.html?spm=2114.12010612.0.0.2vhD38)
2. **pwer adapter**: 5-12v you can powerd on with adapter or micr-usb cable.

### Let's get started to burn firmware 
<br>

1. [download firmware](https://github.com/RAKWireless/wiscore/raw/master/release/)

2. Power On. A few minutes later you will find the wireless "WisCore_xxxxxx" or "WisAP_xxxxxx", then connect it;

	Such as "WisCore_EE000C" or "WisAp_EE000C"

3. After connected ,input ip address to enter LinkSmart website
	
	http://192.168.230.1

	![](https://github.com/RAKWireless/wiscore/raw/master/img/ota_web_upgrade1.png)

4. Set password at least 6 characters and login

	Input password,click "SUBMIT"

	![](https://github.com/RAKWireless/wiscore/raw/master/img/ota_web_upgrade1.png)

	Re-enter password, click "SIGN IN"
	
	![](https://github.com/RAKWireless/wiscore/raw/master/img/ota_web_upgrade2.png)

5. Upgrade

+ **LinkSmart Web**
	
	click "UPGRADE FIRMWARE"

	![](https://github.com/RAKWireless/wiscore/raw/master/img/ota_web_upgrade3.png)

	choose firmware,click "UPGRADE & RESTART"

	![](https://github.com/RAKWireless/wiscore/raw/master/img/ota_web_upgrade4.png)

	then,transfer firmware

	![](https://github.com/RAKWireless/wiscore/raw/master/img/ota_web_upgrade5.png)

	![](https://github.com/RAKWireless/wiscore/raw/master/img/ota_web_upgrade6.png)
	

4. Finally some minutes later, the module will restart at "Apoint mode", and you can see the blue led flash 3 - 4 times a minute<br>


## Upgrade to use Tftpd Tool

### Requirements

1. **Module**: a mt7628/88 board 
- [WisAp Board](https://www.aliexpress.com/store/product/WisAP-MT7628-open-source-hardware-routing-gateway-Openwrt-Arduino-intelligent-speech-recognition-module/2805180_32791851425.html?spm=2114.12010612.0.0.5249afebZoWNAn).
- [WisCore Board](https://www.aliexpress.com/store/product/WisCore-Open-Source-Hardware-Module-built-in-Amazon-Alexa-Voice-Service-function-Compatible-with-Raspberry-Pi/2805180_32811396241.html?spm=2114.12010612.0.0.2vhD38)
2. **USB Cable line**: micro-usb cable for WisBoard power and debug.
3. **Network cable**: internet connection with computer and mt7628/88 module.
4. **tftpd32**: tftp server to transfer firmware with mt7628/88 module - [To download the tftpd32 tool](https://github.com/RAKWireless/wiscore/raw/master/tool/)
5. **Putty**: terminal tool for users to communicate with module - [To download the Putty tool](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html)
6. **pwer adapter**: 5-12v you can powerd on with adapter or micr-usb cable.

### Let's get started to burn firmware

Update firmware through tftp ,so you need connect your 'PC' and module with net-cable, and set the jumper to enter debug mode - [To download the lastest release firmware](https://github.com/RAKWireless/wiscore/raw/master/release/)   
    
1. Download the `tftpd` tool and `terminal` tool( such as SecureCRT or Putty...)
                   
2. Setting the jumpers short ( C_RX---TX0 , C_TX---RX0 ) (debug function)

![](https://github.com/RAKWireless/wiscore/raw/master/img/inf_reg_pic4.png)

3. Connect WisProduct to your PC via USB and you need to install USB-COM driver if the PC remind you. Assume you already installed. you can check "Device Manager" for COM port. Here my WisCore COM port is COM6.

![](https://github.com/RAKWireless/wiscore/raw/master/img/burn_usbdriver.png)

4. Open the Putty and select `Serial` under `Connection type`. In the `Serial line` field, enter the COM port for your WisProduct . In the `Speed field`, type 57600.

![](https://github.com/RAKWireless/wiscore/raw/master/img/burn_set_putty_2.png)

* then click "Open", When you see a blank screen, press the Enter key.

5. Connect lan port to your PC with cable and you need to set the static ipaddr of PC to "192.168.16.123"
   
6. Open tftpd, Copy firmware to your tftpd "Current Directory"(such as D:\ubuntu-share), and start the tftpd as Tftp Server. The Server
interfaces(192.168.16.123) is your PC’s ip.  

![](https://github.com/RAKWireless/wiscore/raw/master/img/burn_set_tftp.png)

7. Power on or type command `reboot` and press the `Enter` key to reboot WisProduct, you will see the following message.
*  select  "2" to load firmware through tftp tool
*  input "y" to enter burn mode
*  press "Enter" ,The device ip is WisProduct’s ip and server ip is your PC’s ip
*  input "firmware name",the same to your firmware in /tftpd/
*  Each step only input once 

![](https://github.com/RAKWireless/wiscore/raw/master/img/burn_log1.png)

   * Then press Enter 
       If it display:T T T T T T T, the network is poor 

![](https://github.com/RAKWireless/wiscore/raw/master/img/burn_log2.png)

   * If it display #####,it’s right .please keep this status and it will enter system 

![](https://github.com/RAKWireless/wiscore/raw/master/img/burn_log3.png)

   * Finally wait some seconds you will see the wireless ssid “WisProduct_xxxxxx”
