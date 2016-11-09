![bbblaptop](https://cloud.githubusercontent.com/assets/10930201/20152199/e348822c-a682-11e6-953c-47569a6ee8f1.png)

I mentioned add Weather Underground data to your bucket in the previous section - here's a quick overview of how to do that:

1. Setup a Wunderground account according to the instructions [here](https://github.com/initialstate/wunderground-sensehat/wiki/Part-1.-How-to-Use-the-Wunderground-API).
2. Run the [streamweather.py](https://github.com/initialstate/cellular-beaglebone-iot-kit/blob/master/streamweather.py) script, being sure to replace line 17 with your Access Key and line 14 with your Wunderground API key.
```
python streamweather.py
```
Checkout your dashboard! It should update every 15 minutes.

> Note: This can eat up whatever cellular data plan you're on pretty quickly, so you may want to increase the time between reads or only stream exactly what you want to see.

[<< Part 4: Your Personal Dashboard](Part-4.-Your-Personal-Dashboard)