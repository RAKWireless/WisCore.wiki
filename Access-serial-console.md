
**You can control module**
+ Through <a href="#serail">Serail Console</a>
+ Through <a href="#telnet">Telnet</a>
+ Through <a href="#ssh2">SSH2</a>

**Notice:The Telnet and SSH2 can only use one**

If you set password in the LinkSmart Web, you can just use SSH2
If you don't set password, you can just use Telnet

## Setup Putty

To access serial console on Windows - [putty](http://www.chiark.greenend.org.uk/~sgtatham/putty/download.html) is recommended.
To access serial drivers [CH340](http://www.driverscape.com/download/usb-serial-ch340)
<a name="serail"></a>
### Through Serial Console

1. Install serial drivers CH340.

2. Connect WisProduct to your PC via USB, right-click "my computer" to choose "Management", then check "Device Manager" for COM port. Here my WisProduct COM port is COM6.

    <div class="text-center">
    <img src="https://github.com/RAKWireless/WisCore/blob/master/img/burn_set_putty_com.png?raw=true" width="50%" height="50%">
    </div>

3. Select `Serial` under `Connection type`. In the `Serial line` field, enter the COM port for your WisProduct. In the `Speed field`, type 57600.

    <div class="text-center">
    <img src="https://github.com/RAKWireless/WisCore/blob/master/img/burn_set_putty_2.png?raw=true" width="50%" height="50%">
    </div>

4. Click `Open`. When you see a blank screen, press the Enter key.

    <div class="text-center">
    <img src="https://github.com/RAKWireless/WisCore/blob/master/img/putty_display_console.png?raw=true" width="50%" height="50%">
    </div>
<a name="telnet"></a>
### Through Telnet

1. Select Telnet, and input ip address,"192.168.230.1"

	<div class="text-center">
	<img src="https://github.com/RAKWireless/WisCore/blob/master/img/remote_console_telnet1.png?raw=true" width="50%" height="50%">
	</div>

2. Click "Open",you will enter the terminal

	<div class="text-center">
	<img src="https://github.com/RAKWireless/WisCore/blob/master/img/remote_console_telnet2.png?raw=true" width="50%" height="50%">
	</div>
<a name="ssh2"></a>
### Through SSH2

1. Use LinkSmart website set password,user name is "root"

	<div class="text-center">
	<img src="https://github.com/RAKWireless/WisCore/blob/master/img/ota_web_upgrade1.png?raw=true" width="50%" height="50%">
	</div>

2. Select SSH, and input ip address,"192.168.230.1"

	<div class="text-center">
	<img src="https://github.com/RAKWireless/WisCore/blob/master/img/remote_console_SSH2_1.png?raw=true" width="50%" height="50%">
	</div>

3. Click "Open",then input user name:"root",and password:you set in LinkSmart Web

	<div class="text-center">
	<img src="https://github.com/RAKWireless/WisCore/blob/master/img/remote_console_SSH2_2.png?raw=true" width="50%" height="50%">
	</div>

4. Finally you will enter the terminal

	<div class="text-center">
	<img src="https://github.com/RAKWireless/WisCore/blob/master/img/remote_console_SSH2_3.png?raw=true" width="50%" height="50%">
	</div>
