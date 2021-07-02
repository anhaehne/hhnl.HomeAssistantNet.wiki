# Calling entity service
Most services related to certain entity types are already implemented in their base classes.

``` csharp
[Automation]
public async Task MyFirstAutomation(InputBooleans.WakeUpLight wakeUpLight)
{
     await wakeUpLight.TurnOffAsync();
}
```

# Other services
You can call any other service by injecting the `IHomeAssistantClient` into the constructor and calling `CallServiceAsync`.

``` csharp
namespace CS4HA.Automations
{
    public class Test
    {
        private readonly IHomeAssistantClient _homeAssistantClient;

        public Test(IHomeAssistantClient homeAssistantClient)
        {
            _homeAssistantClient = homeAssistantClient;
        }

        [Automation]
        public async Task MyFirstAutomation()
        {
            // Turn of the TV
            await _homeAssistantClient.CallServiceAsync(domain: "webostv",
                service: "command",
                serviceData: new
                {
                    command = "system/turnOff"
                });
        }
    }
}
```

Check the [Home Assistant integration documentation](https://www.home-assistant.io/integrations/) to see what services are available and what data to provide. 
Example: [LG webOS Smart TV - HomeAssistant](https://www.home-assistant.io/integrations/webostv/#service-webostvcommand)

# Next
Take a look at: [Schedules](../Schedules)