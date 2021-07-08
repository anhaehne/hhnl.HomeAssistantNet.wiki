Currently only the latest 10 logs from each automation are kept. Those logs only persisted in memory, so when you restart the automation host, the logs are gone. To keep the logged information for longer you can use 3rd party logging libraries that support logging to file.

This example uses serilog as log provider. You can of cause use any log provider that is compatible with `Microsoft.Extensions.Logging`.

### Step 1: Add serilog nuget package
Add the nuget package `Serilog.Extensions.Logging.File` to your project.

### Step 2: Add the logging provider

Go to your `Startup.cs` file and add the following override to the class: 
``` csharp
protected override void ConfigureHost(IHostBuilder hostBuilder)
{
    base.ConfigureHost(hostBuilder);
    hostBuilder.ConfigureLogging((context, logging) =>
    {
        logging.AddFile(context.Configuration.GetSection("FileLogging"));
    });
}
```

### Step 3: Configure serilog
Add a new `appsettings.json` file in your project. Make sure you set the `Copy to Output Directory` in the properties to `Copy always`. 
Add the following: 
``` json
{
  "FileLogging": {
    "PathFormat": "logs/{Date}.log",
    "LogLevel": {
      "Default": "Information",
      "System.Net.Http.HttpClient": "Warning"
    },
    "RetainedFileCountLimit": 30,
    "OutputTemplate": "{Timestamp:o} [{Level}] ({SourceContext}) {Message}{NewLine}{Exception}"
  }
}

```

Once deployed, the log files should appear in your `deploy/logs` folder.