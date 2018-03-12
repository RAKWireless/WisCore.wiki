# Welcome to the WisAp wiki!

## OverView
<div align=center> <img src="https://github.com/RAKWireless/wiscore/raw/master/img/wisap_overview.png" /> </div>

WisAp is as a router. It's based on openwrt,if you are the first compiler SDK you need to choose to use the product type and then set the compiler environment. so that the next time you recompile the same types of products when there is no need to in the environmental settings unless you want to switch to other types of products. 

### Required	
Before you get started, let's review what you'll need.<br>	
1. WisAp development board -  Buy at Rakwireless - [wisapBoard](//www.aliexpress.com/store/product/WisAP-MT7628-open-source-hardware-routing-gateway-Openwrt-Arduino-intelligent-speech-recognition-module/2805180_32791851425.html?spm=2114.12010615.0.0.19224b5bsq3LC5)<br> 	
2. Micro-USB power cable<br>
3. Network Cable - Ethernet for download firmware to wiscore board and surf the ineternet<br>		
4. Get WisAp APP - [WisAp](https://www.pgyer.com/wisap)
### Let's get start to compiler wisAp SDK
The original WisAp SDK on a wisap board project required manual download and compile to run. To make the process faster and easier, we’ve included an compile install script with the project that will take care of all the heavy lifting. Not only does this reduce setup time to less than an hour on our wiscore board, it only requires developers to adjust three variables in a single install environment script - build/envsetup.sh .
	
#### Step 1: Clone the WisAp-SDK
Open terminal, and type the following:<br>

    cd Desktop
    git clone https://github.com/RAKWireless/WisCore-SDK.git


#### Step 2: to set compile environment
Before you run make, you need to set compile environment for the products you use with envsetup.sh, now we want to use the wisap, so we should choose wisAp products types. 

    cd ~/Desktop/WisCore-SDK
    ./build/envsetup.sh wisAp hgw

#### Step 3: Run Make to compile
You are now ready to run make command to compile. This will install all dependencies, including to compile openwrt and related application


To run the make, open terminal and navigate to the folder where the project was cloned. Then run the following command in the SDK directory:

    make

Finally compiled generated files firmware in the folder out/target/bin

**Note: if you have selected the product and want to comiple other product,you need "make clean" then rebuild**

#### Step 4: burn the firmware to wisap board
copy the firmware to windows - [To download the latest firmware](https://github.com/RAKWireless/wiscore/blob/master/release/wisap/)

    cp ~/Desktop/WisCore-SDK/out/target/bin/firmware /windows/
    
[How to burn firmware to Board](https://github.com/RAKWireless/wiscore/wiki/Burn-firmware-to-MT762x-Board)<br>

Finally, you can use it as a router, but if you want to use it as "station mode", please [setup wifi](https://github.com/RAKWireless/wiscore/wiki/Setup-Wireless)

* Button1: on Mother Board , single click, it will recover from "ap" mode to "sta" mode, press it about 5 seconds, the device will recovery factory.
