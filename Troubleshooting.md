## host.json

Update the host.json because the Mqtt package logs to category ```Host.Triggers.Mqtt```

Example host.json:
``` json
{
    "logger": {
        "categoryFilter": {
            "categoryLevels": {
                "Host.Triggers.Mqtt": "Trace"
            }
        }
    },
    "tracing": {
        "consoleLevel": "verbose"
    }
}
```

## Azure

Monitor recent runs:
* Go to the Function in the Azure Portal
* Click to the monitor menu item
* See if the Function has run recently

If not:

* Go to the 'Platform features' tab
* Make sure Application Insights is enabled for this function
* Open the 'Diagnostics Logs'
* Set 'Application Logging' to 'on' with the desired loglevel
* Restart your function

When using Application Insights:

* Go to Application Insights and take a look at the logging

When **not** using Application Insights:
 
* Go to the 'Platform features' tab
* Click 'Advanced Tools (Kudu)'
* In Kudu, go to the Debug Console
* Read the logfiles in 
     * ```home\LogFiles```
     * ```home\LogFiles\Application\Functions\Host```
     * ```home\LogFiles\Application\Functions\function\<<yourfucntionname>>``` 