For this part I used [this Grove Air Quality sensor](https://www.seeedstudio.com/Grove---Air-quality-sensor-v1.3-p-2439.html). Like the light sensor, just plug one end of the included wire into the sensor and the other end into the correct type of port on the cape.

I connected mine to the Analog 0 port (clearly marked on the Grove cape itself).

![img_1698](https://cloud.githubusercontent.com/assets/10930201/20016055/e41eb702-a28b-11e6-9471-853a4f318104.JPG)

To test your air quality sensor, run the [airquality.py](https://github.com/initialstate/cellular-beaglebone-iot-kit/blob/master/airquality.py) script:
```
python airquality.py
```
Be sure to change the pin number if you used a different one. If everything's working correctly, you should see the exact reading and a relative air quality level print out!

> Note: The Adafruit BBIO library should already be installed on your Beaglebone, but if you get an error that it's not found run the script with **sudo**.

[<< Part 3: Light Sensor](Part-3.-Light-Sensor) - [Part 4: Streaming >>](Part-4.-Streaming)