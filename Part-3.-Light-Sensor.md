For this part I used [this Grove Light sensor](https://www.seeedstudio.com/Grove-Light-Sensor-p-746.html). The beauty of these sensors is that, to connect them to the Beaglebone, you just need to plug one end of the included wire into the sensor and the other end into the correct type of port on the cape.

I connected mine to the Analog 2 port (clearly marked on the Grove cape itself).

![img_1697](https://cloud.githubusercontent.com/assets/10930201/20016054/e41e76b6-a28b-11e6-88d5-853527bfd289.JPG)

To test your light sensor, run the [light.py](https://github.com/initialstate/cellular-beaglebone-iot-kit/blob/master/light.py) script:
```
python light.py
```
Be sure to change the pin number if you used a different one. If everything's working correctly, you should see the exact reading and a relative brightness level print out!

> Note: The Adafruit BBIO library should already be installed on your Beaglebone, but if you get an error that it's not found run the script with **sudo**.

> Further note: The light sensor does _not_ measure in lumen or any unit in particular - it's measurements simply reflect the trend of light intensity.

[<< Part 3: Connecting the Grove Cape](Part-3.-Connecting-the-Grove-Cape) - [Part 3: Air Quality Sensor >>](Part-3.-Air-Quality-Sensor)