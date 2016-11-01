In my opinion, SSHing into the Beaglebone Black over an ethernet connection is the easiest way to deal with it. I just plug in an ethernet cord, power on the Beaglebone, and then scan my network for it to get it's IP address. If you'd rather SSH over a USB connection to your laptop, [Adafruit has a great tutorial](https://learn.adafruit.com/ssh-to-beaglebone-black-over-usb/overview). Note: You'll still need to plug in an ethernet cord to give your Beaglebone an internet connection!

### Update the Software
When you're in, update your software:

```bash
apt-get update
apt-get upgrade
```

Now update your kernel (you should be running Debian by default) and reboot:
```bash
cd /opt/scripts/tools/
./update_kernel.sh
reboot
```

Your SSH connection should drop, but you can pull it back up as soon as the Beaglebone finishes rebooting.

> Note: These commands should all work if you are SSHed in as the root user. If you're working as the debian user, you may need to add "sudo" to the front of the commands. The default password for the Beaglebone is "temppwd".

### Test Over a Serial Connection
The cellular cape will automatically load a device tree overlay that initiates UART2, UART4, CAN1, and 2 GPIOs. To talk to the cellular cape we are going to use picocom:

```bash
apt-get install picocom
```

Start picocom at a baud rate of 115200:

```bash
picocom -b 115200 /dev/ttyO4
```

You should see some text and notice that the terminal prompt has disappeared. You are now talking directly to the cellular modem.

Type **AT** and hit return. You should receive the response "OK". Next we are going to program the APN: **AT+CGDCONT=1,"IP","neo.iot.net"**. You should see another "OK" response.

Now we're going to try pinging a network. Commands in bold should be entered - the text following them is what you should see in response:

**#MWI: 1,1,0**

**AT+CREG?**
```
+CREG: 0,5
OK
```
**AT#SGACT=1,1**
```
#SGACT: 10.134.190.225
OK
```
**AT#PING="www.aeris.net"**
```
#PING: 01,"174.120.146.146",23,50
#PING: 01,"174.120.146.146",23,50
#PING: 01,"174.120.146.146",23,50
#PING: 01,"174.120.146.146",23,50
OK
```

Exit picocom with **Ctl-A** followed by **Ctl-X**.

Hooray! We can reach a website! But what we really want to do is transmit data over a cellular connection, so let's set up a service to allow that.

### Setting up the PPP Connection
We're going to use [Adafruit's Fona tutorial](https://learn.adafruit.com/fona-tethering-to-raspberry-pi-or-beaglebone-black/overview) as a base for our PPP configuration.

First we'll download a PPP configuration file inside of the /etc/ppp/peers/ directory:

```
cd /etc/ppp/peers/
wget https://raw.githubusercontent.com/adafruit/FONA_PPP/master/fona
```

There are some parts of this file that we need to edit:
```
nano fona
```

On the sixth line we need to add our APN. For the Neo Aeris SIM card, this is neo.iot.net. So your line should look like this:
```
connect "/usr/sbin/chat -v -f /etc/chatscripts/gprs -T neo.iot.net"
```

In the next section we just need to uncomment the line for the Beaglebone - remove the "#" in front of "/dev/ttyO4".

There are also a couple settings to add to the bottom of the file:
```
debug
updetach
```

You can see what the entire file should look like once you're done editing [here](https://github.com/initialstate/cellular-beaglebone-iot-kit/blob/master/fona).

Save this with **Ctl-X**, **Y**.

You'll notice that the line we added our APN to references another file - we also need to edit this:
```
nano /etc/chatscripts/gprs
```

Towards the bottom of the file you'll see the line:
```OK              AT+CGDCONT=1,"IP","\T","",0,0```

Change this to:
```OK              AT+CGDCONT=1,"IP","\T"```

You can also see what this file should look like in its entirety [here](https://github.com/initialstate/cellular-beaglebone-iot-kit/blob/master/gprs).

Save and exit the file.

[<< Part 2: Using the Cellular Connection](Part-2.-Using-the-Cellular-Connection) - [Part 2: Cellular Testing >>](Part-2.-Cellular-Testing)