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

* Go to the Function in the Azure Portal
* Go to the 'Platform features' tab
* Open the 'Diagnostics Logs'
* Set 'Application Logging' to 'on' with the desired loglevel
* Go back to the 'Platform features' tab
* Open 'Advanced Tooling (Kudu)'
* 