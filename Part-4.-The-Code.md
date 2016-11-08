If streaming while SSH'd in to the Beaglebone worked earlier, then it's time to try streaming over our cellular connection.

With a few minor tweaks to the sensor code from before, we can easily stream our brightness and air quality levels to Initial State. You can also just try running the example script again.

**Make sure you are directly connected to your Beaglebone and are not using any other form of internet connection.**

Turn on the cellular connection (remember to use _sudo_ if you're using a user other than "root"):
```
pon fona
```

Run the example script again:
```
python is_example.py
```
_OR_ try a [modified version of the light sensor reading script](https://github.com/initialstate/cellular-beaglebone-iot-kit/blob/master/streamlight.py):
```
python streamlight.py
```
And the [air quality script](https://github.com/initialstate/cellular-beaglebone-iot-kit/blob/master/streamairquality.py):
```
python streamairquality.py
```

Check your [Initial State dashboard](https://app.initialstate.com/#/tiles) to see your new buckets pop up. If they don't appear, you may need to check your cell connection.

If you want any of these scripts to run uninterrupted once you start them, just add "nohup" to the beginning and "&" to the end, like so:
```
nohup python streamlight.py &
```

[<< Part 4: Initial State](Part-4.-Initial-State) - [Part 4: Your Personal Dashboard >>](Part-4.-Your-Personal-Dashboard)

