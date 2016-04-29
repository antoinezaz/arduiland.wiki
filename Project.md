Create an automatic fan which activate regarding the current temperature.
On the Android application, display in graphic the motor's activity regarding temperature.
Configure the temperature's limite from the application to the Arduino.

## Server
We use mongo Lab to stock the data.
Mongo provides automatically the different services:
* create
* update
* list
* show

Our database has 2 collections.
The first is used to set the configuration, such as the temparture's limite.
The second collection is used to create a new Temperature object, which contains:
* temperature celcius
* boolean to know if the fan is actived
* humidity in percent

To communicate with the server, we implement the retrofit library in the mobile application.

To set the temperature limit:
[Show the interface class](https://github.com/antoinezaz/arduiland/blob/master/project/VentiloMolo/app/src/main/java/com/cassone/devmalin/ventilomolo/TemperatureService.java)

```
@POST("Setting")
Call<JSONObject> registerUser(@Query("apiKey") String apiKey, @Body Setting max_temp);
```



