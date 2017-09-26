# Setup Wireless

## Introduction

WisProduct is set to "Access Point Mode" as default, and you have to connect it to an existing wireless network before enjoying the speech recognition with the Internet.

when first power on the WisAvs module's wireless is "Access Point Mode",the blue LED blinks fast,and the ssid is "WisProduct_xxxxxx",such as "WisCore_EE000C" or "WisAp_EE000C"

## Three are two methods to setup wireless:
- to setup Wi-Fi through <a href="#app">app</a>
- to setup Wi-Fi through <a href="#cmd">command line</a>
- to setup Wi-Fi through <a href="#web">website</a>
<a name="app"></a>
### to setup Wi-Fi through App

1. Download APP:
IOS:Ios app store
Android:[wiscore](https://www.pgyer.com/wiscore)

2. Connect to the wireless “WisProduct_mac address”

![](https://github.com/RAKWireless/wiscore/raw/master/img/app/wiscore_app0.png)

3. Open the app “WisCore”, click “+” to add network, if the led flashed quickly select the “LED status” ,then “CONTINUE”

![](https://github.com/RAKWireless/wiscore/raw/master/img/app/wiscore_app19.png)

4. Input your router’s id and password ,then “CONTINUE” you will see a progress bar, wait a few seconds it will access ,and led flash seconds slowly, finally the led always on
   Ensure your phone and module connect to the same router, if not ,”Switch to other network” to choose

![](https://github.com/RAKWireless/wiscore/raw/master/img/app/wiscore_app20.png)

5. Click “LET’S GO!”, it will skip main page ,then the module will be "station mode"

<a name="cmd"></a>
### to setup Wi-Fi through CommandLine

In this way, you first need access the serial console - [setup console](https://github.com/RAKWireless/wiscore/wiki/Access-serial-console), in the terminal, you can use commands to setup Wi-Fi params to connect a router.
1. Set Wi-Fi Mode: to switch from AP to Station mode
    ```
        uci set wireless.radio0.linkit_mode=sta
    ```
2. Set associate a route with SSID:
    ```
        uci set wireless.sta.ssid=<YOUR ROUTER SSID>
    ```
3. Set Password & Encryption:
    ```
	    uci set wireless.sta.key=<YOUR ROUTER PASSWORD>

        uci set wireless.sta.encryption=psk2
    ```
4. Commit to save the params:
    ```
	uci commit wireless
    ```
5. Restart Network Or re-power:
    ```
	/etc/init.d/network restart
    or
	reboot
    ```
<a name="web"></a>
### to setup Wi-Fi through Website	
	
1. Power on, when the blue LED blinks, it in AP mode, then connect wireless "WisProduct_macaddr"

2. input url:http://192.168.230.1

3. set password, and click "SUBMIT", then re-input password, and click "SIGN IN"

4. in the website, click "Network" ,in "AP mode" you can change "Network name" and "Password"
If you want to connect it to a router,please continue

![](https://github.com/RAKWireless/wiscore/raw/master/img/setup_wifi_ch_ap.png)

5. click "Station mode", then click "Detected Wi-Fi network" 

![](https://github.com/RAKWireless/wiscore/raw/master/img/setup_wifi_ch_sta.png)

And you will see your router's SSID, if not click "REFRESH", then re-click

![](https://github.com/RAKWireless/wiscore/raw/master/img/setup_wifi_scan.png)

6. input password,and click "CONFIGURE & RESTART"

![](https://github.com/RAKWireless/wiscore/raw/master/img/setup_wifi_router.png)

7. then it will display a reminder, click "ok"

![](https://github.com/RAKWireless/wiscore/raw/master/img/setup_wifi_connect.png)

8. a few seconds later, it will restart with "Station mode"

### "Station Mode"
Finally the module will be "station mode", in this mode, you can [set console](https://github.com/RAKWireless/wiscore/wiki/Access-serial-console) and use command line "ifconfig" to check the IP address,
the "apcli0" interface is station message, and the blue LED is ON always

![](https://github.com/RAKWireless/wiscore/raw/master/img/check_station_ip.png)

### Recover "Access Point mode"
If you want to recover to "Access Point mode", press `SW1` button about 5 seconds. A few minutes later, it will restart in "Access Point mode", and the blue LED blinks fast
