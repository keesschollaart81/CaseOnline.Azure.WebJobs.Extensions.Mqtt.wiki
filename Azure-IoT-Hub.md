It is possible to connect to Azure IoT Hub. How to use IoT Hub as a MQTT Broker is well documented at [this page](https://docs.microsoft.com/en-us/azure/iot-hub/iot-hub-mqtt-support).

This is what a MQTT connectionstring to IoT Hub looks like:

``` 
Server=<<iothub-host>>.azure-devices.net;Username=<<iothub-host>>.azure-devices.net/<<deviceid>>/api-version=2016-11-14;Password=SharedAccessSignature sr=<<iothub-host>>.azure-devices.net%2Fdevices%2F<<deviceid>>&sig=<<sig>>&se=<<se>>;ClientId=<<deviceid>>;
```