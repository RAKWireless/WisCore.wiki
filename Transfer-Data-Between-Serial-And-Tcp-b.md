# Tunnel To Transfer Data Between Serial And Tcp

## Descraption

1. **http command**
<br>
The **baudrate** is **115200**, and **tcp port** is **5005** by default,but you can change them through http command,
in Apoint mode, ip address: 192.168.230.1

* Open Tunnel

	192.168.230.1/server.command?command=open_tunnel
	
* Close Tunnel

	192.168.230.1/server.command?command=close_tunnel
	
* Tunnel Port
get port

	192.168.230.1/server.command?command=tunnel&get_port
	
set port

	192.168.230.1/server.command?command=tunnel&set_port&value=6006
	
* Tunnel Baudrate
get baudrate

	192.168.230.1/server.command?command=tunnel&get_baudrate
	
set baudrate

	192.168.230.1/server.command?command=tunnel&set_baudrate&value=9600
	
<br>
2. **Uart Baudrate**: 9600  19200   38400   57600 115200  230400

3. **Tunnel Protocol**

3.1. **Bits**

+ Id:       2 Bytes
+ Cmd Type: 1 Byte
+ Cmd:      2 Bytes
+ Status:   1 Byte
+ Parity:   2 Bytes
+ Length:   2 Bytes
+ Data:     based on Length

3.2. **Commands Description**

+ Id:       0xAA 0xAA
+ Cmd Type: 0x00(Set)                  0x01(Get)
+ Cmd:      0x00 0x00(Open Tunnel)     0x00 0x01(Close Tunnel)    0x00 0x02(Send Data)
+ Status:   0x00(Ok)                   0x01(Fail)                 responsed 
+ Parity:   0x00 0x00(None)
+ Length:   0x00 0x00                  send data > 0,don't send data 0x00 0x00
+ Data:     If Cmd == 0x02 use this

3.3. **Uart Command**
<br>
* Open Tunnel

	0xAA 0xAA 0x00 0x00 0x00 0x00 0x00 0x00
	
* Close Tunnel

	0xAA 0xAA 0x00 0x00 0x01 0x00 0x00 0x00

* Send Data

	0xAA 0xAA 0x00 0x00 0x02 0x00 0x00 0x00 0x00 0x05 0x14 0xE0 0xFA 0x96 0xCB
	

## To Use Tunnel

### Step 1 To Download Tools For Test

* Test for tcp - to download [NetAssist](https://github.com/RAKWireless/wiscore/raw/master/tool/NetAssist.exe)
* Test for uart - to download [UartAssist](https://github.com/RAKWireless/wiscore/raw/master/tool/UartAssist.exe)

### Step 2 To Opne Tunnel

* Through Http Command
* Through Uart Command

#### Through Http Command



#### Through Uart Command