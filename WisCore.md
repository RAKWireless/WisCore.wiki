# Welcome to the WisCore wiki!

## OverView
<div align=center> <img src="https://github.com/RAKWireless/wiscore/raw/master/img/wiscore_overview.png" /> </div>

WisCore also called Amazon Alexa Module . It is based on openwrt and use Amazon Alexa interface which provided voice technology by Amazon AVS .If you are the first compiler SDK you need to choose to use the product type and then set the compiler environment. so that the next time you recompile the same types of products when there is no need to in the environmental settings unless you want to switch to other types of products. 

### Required Hardware	
Before you get started, let's review what you'll need.<br>	
1.WisCore development board -  Buy at Rakwireless - [wiscoreBoard](https://www.aliexpress.com/store/product/WisCore-Open-Source-Hardware-Module-built-in-Amazon-Alexa-Voice-Service-function-Compatible-with-Raspberry-Pi/2805180_32811396241.html?spm=2114.12010608.0.0.3tOvIP)<br> 	
2.wisAudio board - Buy at Rakwireless - [AudioBoard](https://www.aliexpress.com/store/product/WisCore-Open-Source-Hardware-Module-built-in-Amazon-Alexa-Voice-Service-function-Compatible-with-Raspberry-Pi/2805180_32811396241.html?spm=2114.12010608.0.0.3tOvIP)<br>
3.Micro-USB power cable<br>
4.Network Cable - Ethernet for download firmware to wiscore board and surf the internet<br>		
### Let's get start to compiler wisCore SDK
The original WisCore SDK on a wiscore board project required manual download and compile to run. To make the process faster and easier, we’ve included an compile install script with the project that will take care of all the heavy lifting. Not only does this reduce setup time to less than an hour on our wiscore board, it only requires developers to adjust three variables in a single install environment script - build/envsetup.sh .
	
#### Step 1: Clone the WisCore-SDK
Open terminal, and type the following:<br>

    cd Desktop
    git clone https://github.com/RAKWireless/WisCore-SDK.git


#### Step 2: to set compile environment 
Before you run make, you need to set compile environment for the products you use with envsetup.sh, now we want to use the Amazon Alexa function so we should choose wisCore products types. 

    cd ~/Desktop/wiscore
    ./build/envsetup.sh wisCore hgw

#### Step 3: Run Make to compile
**Note: if you want to use alexa, you need fill in the "User ID" and "License"
provided by Rakwireless in products/wisCore/application/wisapps-2.2/alexa_demo/src/plugin_alexa.h (line 28,29)**

You are now ready to run make command to compile. This will install all dependencies, including to compile openwrt and related application

To run the make, open terminal and navigate to the folder where the project was cloned. Then run the following command in the SDK directory:

    make

Finally compiled generated files firmware in the folder out/target/bin

**Note: if you have selected the product and want to comiple other product,you need "make clean" then rebuild**

#### Step 4: burn the firmware to wiscore board
copy the firmware to windows - [To download the latest firmware](https://github.com/RAKWireless/wiscore/blob/master/release/wiscore/)

    cp ~/Desktop/WisCore/out/target/bin/firmware /windows/
    
[How to burn firmware to WisCore Board](https://github.com/RAKWireless/wiscore/wiki/Burn-firmware-to-MT762x-Board)<br> 


### Application Introduction

Here you can use alexa function, so if you want to sign in Alexa click - [How to sign in Alexa](https://github.com/RAKWireless/wiscore/wiki/Login-Alexa-Through-App)<br> 

#### Button Introduction

+ Button1: on Mother Board , press it about 5 seconds, it will recover from "ap" mode to "sta" mode
+ Button2:on Audio Sub Board , press it to mute

