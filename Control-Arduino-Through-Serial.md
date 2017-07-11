# Control Arduino Through Serial

Here you can use C & python for program in wiscore, and control Arduino through Uart2 

**Note: uart0 used as debug,  uart1 we have used as tunnel which transfer data between uart1 and tcp**

## Step 1 install Arduino IDE

### 1.1 Get IDE - [download arduino IDE](https://www.arduino.cc/en/Main/Software), then install it  

![](https://github.com/RAKWireless/wiscore/raw/master/img/arduino_ide.png)


### 1.2 Open the arduino IDE and choose "Tools":

	Board:"Arduino Leonardo ETH"

	Port:"COMn (Arduino Leonardo ETH)"

	Programmer:"Arduino as ISP"



## Step 2 control arduino through uart2


### 2.1 You need enable Uart2 - [How to enable Uart2](https://github.com/RAKWireless/wiscore/wiki/Introduce-uart)

### 2.2 Power on with usb, and you will find the COM in "Device Manager"

![](https://github.com/RAKWireless/wiscore/raw/master/img/arduino_com.png)

### 2.3 Connect arduino and wiscore

**table:**

| Arduino | WisCore Uart2 | WisCore Print |
| :------: | :----: | :-----------: |
| RX | UART_TXD2 | PWM2 |
| TX | UART_RXD2 | PWM3 |
| GND | \ | GND |


**picture:**

![](https://github.com/RAKWireless/wiscore/raw/master/img/control_arduino.png)


## Step 3 Software for arduino and wiscore

###
