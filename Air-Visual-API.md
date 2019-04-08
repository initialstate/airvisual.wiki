<img width="1152" alt="airvisual" src="https://user-images.githubusercontent.com/43038812/55750701-7d020280-5a09-11e9-9b30-8be64ebcc358.png">

AirVisual has an air quality (AQI) and pollution [API](https://www.airvisual.com/air-pollution-data-api) that allows up to 10,000 API calls per month for free. You can sign up for the Community tier. Once you sign up, you can go to My Air and the API tab. It is here that you will find your API keys and documentation on the API.

Click the +New Key button to create our first API access key. For Select Plan, use the dropdown to select Community and click Create. If all goes well you'll see a success message and you can head back to your API dashboard to find your new key information. The Key value (numbers and characters) is what you'll need for this project.

If you peruse the API documentation you will see there are multiple kinds of API calls you can make. For this project we want to get the nearest city data based on GPS coordinates. For this call you'll need your longitude, latitude, and API key. Enter those parameters into the call below, put that into an address bar on your browser, and hit enter.

     api.airvisual.com/v2/nearest_city?lat={{LATITUDE}}&lon={{LONGITUDE}}&key={{YOUR_API_KEY}}

This will return the nearest city's data based on the GPS coordinates. It will look something like this:

     {"status":"success","data":{"city":"Nashville","state":"Tennessee","country":"USA","location":
     {"type":"Point","coordinates":[-86.7386,36.1767]},"current":{"weather":{"ts":"2019-04-08T19:00:00.000Z",
     "__v":0,"createdAt":"2019-04-08T19:04:18.662Z","hu":88,"ic":"04d","pr":1012,"tp":18,"updatedAt":
     "2019-04-08T19:46:53.140Z","wd":90,"ws":3.1},"pollution":{"ts":"2019-04-08T18:00:00.000Z",
     "aqius":10,"mainus":"p2","aqicn":3,"maincn":"p2"}}}}

I recommend using a [JSON formatter](https://jsonformatter.org/json-parser) to get a better view of the data. If you use that it will look a little like this instead:

        "status":"success",
        "data":{
            "city":"Nashville",
            "state":"Tennessee",
            "country":"USA",
            "location":{
                "type":"Point",
                "coordinates":[-86.7386,36.1767]},
            "current":{
                "weather":{
                    "ts":"2019-04-08T19:00:00.000Z",
                    "__v":0,"
                    createdAt":"2019-04-08T19:04:18.662Z",
                    "hu":88,"
                    ic":"04d",
                    "pr":1012,
                    "tp":18,
                    "updatedAt":"2019-04-08T19:46:53.140Z",
                    "wd":90,
                    "ws":3.1},
                "pollution":{
                    "ts":"2019-04-08T18:00:00.000Z",
                    "aqius":10,
                    "mainus":"p2",
                    "aqicn":3,
                    "maincn":"p2"

We can easily see now that we have information on location, weather, and pollution. The two values we focus on for this project is the Air Quality Index US (aquis) and Main Pollutant (mainus). The Air Quality Index value tells us what the local air quality value is and how that pertains to your health. The color coded chart is below. The main pollutant tells us what is the main pollutant in the air is for your area (particulate matter, nitrogen oxide, ozone, carbon monoxide, sulfur oxide). These pollutants are typically byproducts of smoke stacks or vehicle emissions.

<img width="654" alt="aq index" src="https://user-images.githubusercontent.com/43038812/55750675-6bb8f600-5a09-11e9-80ae-35af2640aa3b.png">
 

Now that we know how to use the Air Visual API, the next thing we will need is a dashboard platform to display the data.

[<< Part 1: How to Use the AirVisual API](Part-1.-How-to-Use-the-AirVisual-API) - [Part 2: Initial State >>](Part-2.-Initial-State)