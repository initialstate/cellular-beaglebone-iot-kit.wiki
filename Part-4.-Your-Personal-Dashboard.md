![bbblaptop](https://cloud.githubusercontent.com/assets/10930201/20152199/e348822c-a682-11e6-953c-47569a6ee8f1.png)

Streaming the light level and air quality is cool, and seeing it update in real-time on a web-based dashboard is cooler, but the dashboard is a bit plain.

<img width="100%" alt="bbbsample1" src="https://cloud.githubusercontent.com/assets/10930201/20117581/e293d94c-a5c6-11e6-8822-aa9a1e798f2e.png">

Adding some weather data from [Wunderground](https://www.wunderground.com/) definitely jazzes it up.

<img width="100%" alt="bbbsample2" src="https://cloud.githubusercontent.com/assets/10930201/20149526/47dfa69a-a677-11e6-8daf-29cf8ed5d50a.png">

Actually, you can [add as much data from as many sources as you'd like](http://support.initialstate.com/knowledgebase/articles/503216-python-streamer-appending-to-an-existing-bucket) - so long as you keep the **bucket key** the same across all of your streamer calls.

This means that your bucket can show data from the BBB, an [IFTTT applet](http://blog.initialstate.com/using-amazon-echo-and-ifttt-to-create-a-scoreboard/), [Google Sheets](http://blog.initialstate.com/update-your-real-time-dashboard-with-google-sheets/), a [Raspberry Pi](http://blog.initialstate.com/know-whos-at-the-office-with-the-raspberry-pi/), and even more!

[<< Part 4: The Code](Part-4.-The-Code) - [Part 5: (Bonus) Adding Weather Data >>](Part-5.-Adding-Weather-Data)