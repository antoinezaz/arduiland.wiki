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

