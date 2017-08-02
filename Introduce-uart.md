# Enable Uart

## Introduction

There are 3 uarts, Uart0, Uart1, Uart2.

WisCore: Uart0 & Uart1 is enabled by default, Uart0 just as debug port, Uart1 as
a tunnel [transfer data](https://github.com/RAKWireless/wiscore/wiki/Transfer-Data-Between-Serial-And-Tcp)
		
WisAp: Uart0 is Enabled by default, and just as debug port

Uart0: TX0,RX0 

Uart1: TXD1,RXD1

Uart2: pwm2(TXD2),pwm3(RXD2)

![](https://github.com/RAKWireless/wiscore/raw/master/img/inf_reg_pic10.png)

### Uart0 Information: 

Enabled by default, it's Debug Port, the Baudrate is 57600

You can use it through setting jumpers in [Introduction](https://github.com/RAKWireless/WisCore/Introduction.md), or use it directly

The steps below is how to enable Uart1 & Uart2, so if you want to enable them, follow next steps.

### Uart1 Information:

1. Enable ".dts"

Edit .dts

```
	vi WisCore-SDK/products/wisCore(wisAp)/target/linux/ramips/dts/MT7628.dts
```

add uart1 status

![](https://github.com/RAKWireless/wiscore/raw/master/img/uart1_dts_en.png)

Then save file and re-compile the SDK(in "WisCore-SDK" directory):

        ./build/envsetup.sh wisCore(wisAp) hgw
        make

2. After compiled, you can get the firmware in "WisCore-SDK/out/target/bin/", then burn firmware, [How to burn firmware](https://github.com/RAKWireless/wiscore/wiki/Burn-firmware-to-MT762x-Board)

3. Enter the system and you will see the device "ttyS1" of Uart1

```
	ls /dev/
```

![](https://github.com/RAKWireless/wiscore/raw/master/img/uart1_dev_en.png)

Finally, you can use Uart1



#### Uart2 Information:

1. Configure

```
	cd WisCore-SDK/wiswrt/15.05-rak-rc2

	make menuconfig
```

	kernel modules--->
		Other modules--->
			<*>kmod-serial-8250---

![](https://github.com/RAKWireless/wiscore/raw/master/img/uart2_menuconfig_en.png)


2. Enable ".dts"

```
	vi WisCore-SDK/products/wisCore(wisAp)/target/linux/ramips/dts/MT7628.dts
```

add uart2 status

![](https://github.com/RAKWireless/wiscore/raw/master/img/uart2_dts_en.png)

Then save file and re-compile the SDK(in "WisCore-SDK" directory):

        ./build/envsetup.sh wisCore(wisAp) hgw
        make

3. After compiled, you can get the firmware in "WisCore-SDK/out/target/bin/", then burn firmware, [How to burn firmware](https://github.com/RAKWireless/wiscore/wiki/Burn-firmware-to-MT762x-Board)

4. Enter the system and you will see the device "ttyS2" of Uart2

```
	ls /dev
```

![](https://github.com/RAKWireless/wiscore/raw/master/img/uart2_dev_en.png)

Finally, you can use Uart2
