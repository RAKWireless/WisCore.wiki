# Welcome to the WisCore wiki!

## OverView
<div align=center> <img src="https://github.com/RAKWireless/wiscore/raw/master/img/overview.png" /> </div>

WisAvs also called Amazon Alexa Module . It is based on openwrt and use Amazon Alexa interface which provided voice technology by Amazon AVS .If you are the first compiler SDK you need to choose to use the product type and then set the compiler environment. so that the next time you recompile the same types of products when there is no need to in the environmental settings unless you want to switch to other types of products. 

### Required Hardware	
Before you get started, let's review what you'll need.<br>	
1.WisCore development board -  Buy at Rakwireless - [wiscoreBoard](https://www.aliexpress.com/store/product/WisCore-Open-Source-Hardware-Module-built-in-Amazon-Alexa-Voice-Service-function-Compatible-with-Raspberry-Pi/2805180_32811396241.html?spm=2114.12010608.0.0.3tOvIP)<br> 	
2.wisAudio board - Buy at Rakwireless - [AudioBoard](https://www.aliexpress.com/store/product/WisCore-Open-Source-Hardware-Module-built-in-Amazon-Alexa-Voice-Service-function-Compatible-with-Raspberry-Pi/2805180_32811396241.html?spm=2114.12010608.0.0.3tOvIP)<br>
3.Micro-USB power cable<br>
4.Internet connection - Ethernet for download firmware to wiscore board<br>		
### Let's get start to compiler wisAvs SDK
The original WisCore SDK on a wiscore board project required manual download and compile to run. To make the process faster and easier, we’ve included an compile install script with the project that will take care of all the heavy lifting. Not only does this reduce setup time to less than an hour on our wiscore board, it only requires developers to adjust three variables in a single install environment script - build/envsetup.sh .
	
#### Step 1: Clone the wiscore SDK
Open terminal, and type the following:<br>

    cd Desktop
    git clone https://github.com/RAKWireless/WisCore-SDK.git


#### Step 2: to set compile environment 
Before you run make, you need to set compile environment for the products you use with envsetup.sh, now we want to use the Amazon Alexa function so we should choose wisAvs products types. 

    cd ~/Desktop/wiscore
    ./build/envsetup.sh wisAvs hgw

#### Step 3: Run Make to compile
You are now ready to run make command to compile. This will install all dependencies, including to compile openwrt and related application

Note: Finally compiled generated files firmware in the folder out/target/bin

To run the make, open terminal and navigate to the folder where the project was cloned. Then run the following command:

    cd ~/Desktop/wiscore
    make

#### Step 4: burn the firmware to wiscore board
copy the firmware to windows - [To download the latest firmware](https://github.com/RAKWireless/wiscore/blob/master/release/)

    cp ~/Desktop/wiscore/out/target/bin/firmware /windows/
    
[How to burn firmware to WisCore Board](https://github.com/RAKWireless/wiscore/wiki/Burn-firmware-to-MT762x-Board)<br> 


### Application Introduction

#### Step 5: Get app

1. Android:[wiscore](https://www.pgyer.com/wiscore)
2. Ios: ios app store

#### Step 6: sign in alexa voice sever 

The function is to sign in Amazon’s Alexa Service .And there are two modes to sign in:

+ Ap Mode: the WisCore Board as a router ,you must plug net-cable in "WAN" port, and then connect your phone to WisCore WiFi SSID
+ Station Mode: the WisCore Board as client, you should connect it to a router

##### Ap Mode To Sign In Alexa
1. Power on, wait some times, then you will see the led quick flash and search wireless SSID “WisCore_mac address”, this is ap mode.

2. Plug the net-cable in the module "WAN" port, and connect it to the wireless SSID “WisCore_mac address”

![](https://github.com/RAKWireless/wiscore/raw/master/img/app/wiscore_app0.png)

3. Open the app “WisCore”, click “WisCore_51c428”,you can see the information

![](https://github.com/RAKWireless/wiscore/raw/master/img/app/wiscore_app15.png)

4. click “Device Information” you can see the device version, and click  “Network Information” you can see the “ip”, “mac address”, ”Gateway” and so on.

![](https://github.com/RAKWireless/wiscore/raw/master/img/app/wiscore_app16.png)

5. log in Alexa
   click “Amazon Alexa”, then input your amazon account and password

![](https://github.com/RAKWireless/wiscore/raw/master/img/app/wiscore_app17.png)

   “Sign in” and then wait a few seconds, you will log in Alexa. Finally you can communicate with Alexa as follows

![](https://github.com/RAKWireless/wiscore/raw/master/img/app/wiscore_app18.png)

##### Station Mode To Sign In Alexa

1. Power on, wait some times, then you will see the led quick flash and search wireless id “WisCore_mac address”, this is ap mode.

2. Connect to the wireless “WisCore_mac address”

![](https://github.com/RAKWireless/wiscore/raw/master/img/app/wiscore_app0.png)

3. open the app “WisCore”, click “+” to add network, if the led flashed quickly select the “LED status” ,then “CONTINUE”

![](https://github.com/RAKWireless/wiscore/raw/master/img/app/wiscore_app19.png)

4. input your router’s id and password ,then “CONTINUE” you will see a progress bar, wait a few seconds it will access ,and led flash seconds slowly, finally the led always on
   Ensure your phone and module connect to the same router, if not ,”Switch to other network” to choose

![](https://github.com/RAKWireless/wiscore/raw/master/img/app/wiscore_app20.png)

5. click “LET’S GO!”, it will skip main page, this is setup through APP, if you want to through other methods please [Setup-Wireless](https://github.com/RAKWireless/WisCore/wiki/Setup-Wireless), then you can log in Alexa ,it’s the same to “Ap Mode”
   click “Amazon Alexa”, then input your amazon account and password, if you have signed in last time ,it’s will remember you account ,you should click “Continue” to log in.

![](https://github.com/RAKWireless/wiscore/raw/master/img/app/wiscore_app21.png)

   “Sign in” and then wait a few seconds, you will log in Alexa. Finally you can communicate with Alexa as follows

![](https://github.com/RAKWireless/wiscore/raw/master/img/app/wiscore_app22.png)

#### Step 7: button introduction

+ Button1: on Mother Board , press it about 5 seconds, it will reset the factory
+ Button2:on Audio Sub Board , press it to enter mute mode


#### Step 8: Resource
* [RAK WisCore Guide.pdf](https://github.com/RAKWireless/wiscore/blob/master/Doc/RAK_WisCore_Guide.pdf)
