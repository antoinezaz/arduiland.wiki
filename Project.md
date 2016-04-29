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


## Mobile Application

To communicate with the server, we implement the retrofit library in the mobile application.

To set the temperature limit:
[Show the interface class](https://github.com/antoinezaz/arduiland/blob/master/project/VentiloMolo/app/src/main/java/com/cassone/devmalin/ventilomolo/TemperatureService.java)

```
@POST("Setting")
Call<JSONObject> registerUser(@Query("apiKey") String apiKey, @Body Setting max_temp);
```

[Show register activity](https://github.com/antoinezaz/arduiland/blob/master/project/VentiloMolo/app/src/main/java/com/cassone/devmalin/ventilomolo/RegisterActivity.java)

```
Call<JSONObject> call = temperatureService.registerUser(TemperatureService.API_KEY, setting);
                    call.enqueue(new Callback<JSONObject>() {
                        @Override
                        public void onResponse(Call<JSONObject> call, Response<JSONObject> response) {
                            if (!response.isSuccess()) {
                                Log.d("Register", "error");
                            } else {
                                Log.d("Register", "success");
                                startActivity(new Intent(RegisterActivity.this, MainActivity.class));
                            }
                        }

                        @Override
                        public void onFailure(Call<JSONObject> call, Throwable t) {
                            Log.d("Register", "Failure" + t.toString());
                        }

```

In the main activity, every 5 second, we get the new temperature data to set the graphic.

```
    @POST("Setting")
    Call<JSONObject> registerUser(@Query("apiKey") String apiKey, @Body Setting max_temp);
```

[show the main activity](https://github.com/antoinezaz/arduiland/blob/master/project/VentiloMolo/app/src/main/java/com/cassone/devmalin/ventilomolo/MainActivity.java)


## Communication Raspberry to Server
We use the requests library python to get the setting
```
        req = requests.get("https://api.mlab.com/api/1/databases/arduiland/collections/Setting/5723140afca0fd7cf0f2736c?apiKey=e16CW-yUW4cxtREIjflDYuVWANP6V70W")
        body = json.loads(req.text)
        setTemperatureLimit(body["max_temp"])
```

We use command curl to send the new data:
```
comand = '{"celcius":"'str(tmp)'","isMotorActived":"'str(hum )'","humidity":"'str(mot)'"}'
os.system('curl -i -X POST -H "Content-Type:application/json" -d '+comand+' https://api.mlab.com/api/1/databases/arduiland/collections/Temperature?apiKey=e16CW-yUW4cxtREIjflDYuVWANP6V70W')
```

## Communication Raspberry to Arduino with i2c bus

The raspberry is the master and the Arduino is the slave.

For the raspberry, we use a python script with smbus library
To read data from Arduino, we use:
```
bus.read_byte_data(address_datas, {int})
```

To write data to the Arduino we use:
```
bus.write_byte(address_datas, {int})
```

[show python script](https://github.com/antoinezaz/arduiland/blob/master/project/i2cbus.py)

For the arduino, we use the Wire library

To receive data from Raspberry, we use:
```
 Wire.onReceive(receiveData);
```

To reply to the request, we use:
```
Wire.onRequest(sendData);
```

receiveData and sendData are functions.

In the receiveData function, we read the data from Raspberry:
```
dataReceived = Wire.read();
```

In the sendData we write data to send to Raspberry:
```
Wire.write((byte) dataResponse);
```

[show arduino source](https://github.com/antoinezaz/arduiland/blob/master/project/project.ino)
