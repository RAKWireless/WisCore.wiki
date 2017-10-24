# Login Alexa

Here is how to login Alexa Voice Service for wiscore

+ <a href="#getapp">Get wiscore app</a>
+ Sign in Alexa
    - Setup wifi
    - <a href="#signin">Sign in Alexa</a>

## Step 1: Get WisCore App

<div id="getapp"></div>

1. Android:[wiscore](https://www.pgyer.com/wiscore)
2. IOS: IOS App Store

## Step 2: Sign in Alexa Voice Service
**Note: wiscore app just recognize "WisCore_xxxxxx" and "WisAp_xxxxxx"**

The function is to sign in Amazon’s Alexa Service .So you need configure WisCore to Station Mode

+ Station Mode: the WisCore Board as client, you should connect it to a router

### Step 2-1 Change WisCore To Station Mode

1. Power on, wait some times, then you will see the led quick flash and search wireless id “WisCore_mac address”, this is ap mode.

2. Connect to the wireless “WisCore_mac address”

![](https://github.com/RAKWireless/wiscore/raw/master/img/app/wiscore_app0.png)

3. open the app “WisCore”, click “+” to add network, if the led flashed quickly select the “LED status” ,then “CONTINUE”

![](https://github.com/RAKWireless/wiscore/raw/master/img/app/wiscore_app19.png)

4. input your router’s id and password ,then “CONTINUE” you will see a progress bar, wait a few seconds it will access ,and led flash seconds slowly, finally the led always on
   Ensure your phone and module connect to the same router, if not ,”Switch to other network” to choose

![](https://github.com/RAKWireless/wiscore/raw/master/img/app/wiscore_app20.png)

5. click “LET’S GO!”, it will skip main page, this is setup through APP, if you want to through other methods please [Setup-Wireless](https://github.com/RAKWireless/WisCore/wiki/Setup-Wireless).

### Step 2-2 Sign in Alexa
<div id="signin"></div>
Here you can log in Alexa,click “Amazon Alexa” 
   
   then input your amazon account and password, when you first login

![](https://github.com/RAKWireless/wiscore/raw/master/img/app/wiscore_app17.png)

   if you have signed in last time ,it’s will remember you account ,you should click “Continue” to log in.

![](https://github.com/RAKWireless/wiscore/raw/master/img/app/wiscore_app21.png)

   “Sign in” and then wait a few seconds, you will log in Alexa. Finally you can communicate with Alexa as follows

![](https://github.com/RAKWireless/wiscore/raw/master/img/app/wiscore_app22.png)
