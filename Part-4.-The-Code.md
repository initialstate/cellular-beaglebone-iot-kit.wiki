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
_OR_ try a modified version of the light sensor reading script:
```python

