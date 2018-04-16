It is possible to act as an Azure IoT Hub device using an Azure Function. On the device side of IoT Hub, IoT Hub acts as a MQTT Broker. Using this package you can subscribe to Cloud-To-Device messages and publish Device-To-Cloud messages.

To do this, we need a per-device connectionstring which can **not** be found in the Azure Portal, [read here how to do this](https://docs.microsoft.com/en-us/azure/iot-hub/iot-hub-devguide-security#use-sas-tokens-in-a-device-app). During development these tokens can easily be created using the [Device Explorer](https://github.com/Azure/azure-iot-sdk-csharp/tree/master/tools/DeviceExplorer).

How to use IoT Hub as a MQTT Broker is well documented at [this page](https://docs.microsoft.com/en-us/azure/iot-hub/iot-hub-mqtt-support).

This is what a MQTT connectionstring to IoT Hub looks like:

``` 
Server=<<iothub-host>>.azure-devices.net;Tls=true;Username=<<iothub-host>>.azure-devices.net/<<deviceid>>/api-version=2016-11-14;Password=SharedAccessSignature sr=<<iothub-host>>.azure-devices.net%2Fdevices%2F<<deviceid>>&sig=<<sig>>&se=<<se>>;ClientId=<<deviceid>>;
```

## Example implementations

These two functions show how to process messages and method calls from IoT Hub. They are implemented in the [example project](../../blob/master/src/ExampleFunctions/ExampleIoTHubFunctions.cs#L17-L42)

``` csharp
[FunctionName("CloudToDeviceMessages")]
public static void MyFunction([MqttTrigger("devices/testdevice/messages/devicebound/#")]IMqttMessage message, ILogger logger)
{
    var body = message.GetMessage();
    var bodyString = Encoding.UTF8.GetString(body);
    logger.LogInformation($"{DateTime.Now:g} Message for topic {message.Topic}: {bodyString}");
}

[FunctionName("ReplyToMethodCalls")]
public static void ReplyToMethodCalls(
    [MqttTrigger("$iothub/methods/POST/#")]IMqttMessage request,
    [Mqtt] out IMqttMessage response,
    ILogger logger)
{
    var body = request.GetMessage();
    var bodyString = Encoding.UTF8.GetString(body);

    logger.LogInformation($"{DateTime.Now:g} Request for topic {request.Topic}: {bodyString}");

    var requestId = request.Topic.Split('=').Last();

    var responseBodyString = "{}";
    var responseBodyBytes = Encoding.UTF8.GetBytes(responseBodyString);

    response = new MqttMessage($"$iothub/methods/res/200/?$rid={requestId}", responseBodyBytes, MqttQualityOfServiceLevel.AtLeastOnce, true);
}
```