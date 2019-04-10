Is air quality data just not enough for you? Well there are plenty of options to add more to your dashboard or stream this data into a weather dashboard you already have!

<img width="1553" alt="weather dashboard" src="https://user-images.githubusercontent.com/43038812/55818301-ed695c00-5abb-11e9-832c-9bf4ff0979b3.png">

### Stream Weather & Air Quality Into a Single Dashboard
If you already implemented our [DarkSky API](https://github.com/InitialState/darksky/wiki) or [Hyper-Local Weather Dashboard](https://github.com/InitialState/wunderground-sensehat/wiki) project, you can add this air quality data to your [existing dashboard](https://support.initialstate.com/hc/en-us/articles/360002896492-Send-Data-from-Different-Devices-into-One-Bucket?utm_source=github&utm_medium=article&utm_campaign=%5BS%5D%20-%20%5BTut%5D%20-%20Air%20Quality%20API%20-%20%5BFUS%5D%20-%20data%20into%20one%20bucket). It's pretty simple, all you need to do is change your parameters in the air quality script to have the same bucket name, bucket key, and access key as what you used for your weather dashboard. This will allow the data to be sent into that same dashboard. Now you'll have a total weather dashboard!

### Have Your Weather Python File Make a Call to Run the Air Quality Python File
Another option if you don't want to run two separate programs is to put the air quality python file in the weather project directory. Have the weather project python file make a call to the air quality file so that it runs when your weather file is running. Again, make sure to put the same bucket name, bucket key, and access key so that they run to the same dashboard.

### Create A Single File with Both Weather & Air Quality
And if you are feeling real bold, you can put some of the air quality code into your weather python script and just have a single script to run. It will require a little more coding effort than the other two options but it makes for a simplified program.

### Stream Additional Information from the AirVisual API
As you saw when we made a call to the AirVisual API, it has more information than just air quality. It also provides temperature, humidity, wind speed, wind direction, and atmospheric pressure. We can send that information to Initial State the same way we sent the air quality index value and main pollutant. It only requires you to write a few more if statements.

[<< Air Quality Dashboard](Air-Quality-Dashboard) - [PyPortal Air Quality >>](PyPortal-Air-Quality)