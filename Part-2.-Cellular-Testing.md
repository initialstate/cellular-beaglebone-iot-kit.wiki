Time to test out our new way to access the internet!

For this part you'll need to unplug the ethernet cord so that you aren't accidentally seeing internet traffic from something other than the cellular connection. I personally ran into a bit of difficulty connecting to the Beaglebone via USB, so for this you might need to hook your Beaglebone up to a screen or monitor and use a bluetooth keyboard/mouse.

To turn on the PPPD connection, run:
```
pon fona
```

You should see some text scroll by ending with "Connect: ppp0 <--> /dev/ttyAMA0", "PAP authentication succeeded", and a list of IP addresses. If instead you get "Connect script failed", you can further debug with ```cat /var/log/syslog | grep chat```. Reasons for a failed connection might be bad cell reception (if you're inside a building) or a communication error with the module.

If there were no errors, you are connected to the internet! You can try another ping test, but this time from the command line:
```
ping google.com
```

You can also check for the ppp network interface with:
```
ifconfig
```
You should see a ppp0 interface. If you don't, check on PPPD again.

The PPP connection can be turned off with:
```
poff fona
```

[<< Part 2: Cellular Setup](Part-2.-Cellular-Setup) - [Part 3: Connecting the Grove Cape >>](Part-3.-Connecting-the-Grove-Cape)