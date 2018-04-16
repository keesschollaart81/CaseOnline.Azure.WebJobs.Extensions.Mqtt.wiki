It is possible to act as an Azure IoT Hub device using an Azure Function. On the device side of IoT Hub, IoT Hub acts as a MQTT Broker. Using this package you can subscribe to Cloud-To-Device messages and publish Device-To-Cloud messages.

To do this, we need a per-device connectionstring which can **not** be found in the Azure Portal, [read here how to do this](https://docs.microsoft.com/en-us/azure/iot-hub/iot-hub-devguide-security#use-sas-tokens-in-a-device-app). During development these tokens can easily be created using the [Device Explorer](https://github.com/Azure/azure-iot-sdk-csharp/tree/master/tools/DeviceExplorer).

How to use IoT Hub as a MQTT Broker is well documented at [this page](https://docs.microsoft.com/en-us/azure/iot-hub/iot-hub-mqtt-support).

This is what a MQTT connectionstring to IoT Hub looks like:

``` 
Server=<<iothub-host>>.azure-devices.net;Tls=true;Username=<<iothub-host>>.azure-devices.net/<<deviceid>>/api-version=2016-11-14;Password=SharedAccessSignature sr=<<iothub-host>>.azure-devices.net%2Fdevices%2F<<deviceid>>&sig=<<sig>>&se=<<se>>;ClientId=<<deviceid>>;
```