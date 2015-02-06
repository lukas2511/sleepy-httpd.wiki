# Build toolchain

I used https://github.com/pfalcon/esp-open-sdk, and modified the makefile of this repository to work with that.

- Clone the repository to /opt/Espressif
- Install dependencies: ```sudo apt-get install make unrar autoconf automake libtool gcc g++ gperf flex bison texinfo gawk ncurses-dev libexpat-dev python sed```
- ```make```, wait a few minutes, done.
- Add ```export PATH="${PATH}:/opt/Espressif/xtensa-lx106-elf/bin``` to your .bashrc, .profile, .zshrc, whatever. Or just run it every time you want to use the toolchain.

I found a problem with the sdk, I had to open ```xtensa-lx106-elf/xtensa-lx106-elf/sysroot/usr/include/c_types.h``` and replace the ```#if 0``` at the top with ```#if 1```.

# Build sleepy-httpd

- Clone the repository
- ```git submodule init```
- ```git submodule update```
- ```make```
- Just a note: If you are a person that handles stuff a bit on the slow side, or your application just needs more time, you may want to modify the timeout of sleepy-httpd, look at `user/user_main.c` and look around the end for the line that states ```1 * 60 * 1000```, change it to ```5 * 60 * 1000``` for 5 minutes. Maximum timeout is somewhere around 4500 seconds iirc.

# Connect FTDI and Power to ESP8266

![](https://importhack.files.wordpress.com/2014/11/esp8266-reflash-firmware.png)

- Leave GPIO0 disconnected for now
- You may need an additional 3.3V supply depending on your adapter

# Pre-configure network (optional)

- Open serial console of your choice
- Baudrate 115200 8N1, rest is mostly default settings for any program i ever used
- "AT" should return "OK"
- ```AT+CWMODE=2``` should return "OK" (sets esp8266 into AP mode)
- ```AT+CWSAP="HTTPD","secure",5,3``` should return "OK" (sets esp8266 SSID to "HTTPD" and sets WPA2 passphrase to "secure")
- ```AT+RST``` device should reset, use some wifi device to test connecting to the network, and try to ping "192.168.4.1", iirc that's the default ip (guess you can change it somehow), it should work.

# Add HTML files

Add your html files to the ```html/``` directory of sleepy-httpd.

# Flash firmware

- Connect GPIO0 as in the image above
- Disconnect power shortly, reconnect.
- Type ```make flash```, it should start flashing the first part
- When it says ```sleep 5``` quickly disconnect and reconnect power
- It should start flashing the second part
- Now again, disconnect and reconnect power, and type ```make htmlflash```
- Disconnect GPIO0 and again disconnect and reconnect power
- Done.

# Test

Now you should be able to access the AP and get the html files from the webserver with a wireless device.

Just point your browser to http://192.168.4.1 to see if it works

# Reconfiguration

esp-httpd has a mode to reconfigure the wifi network, to enable that you have to pull GPIO0 to GND for 5 seconds.

- login data is in ```user/user_main.c```
- look at the original readme of esp-httpd for more details
- since i didn't set up sleepy-httpd to disable its sleep-timer, and default timeout is 1 minute, you may run into a few problems if you are too slow ;)