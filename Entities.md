All Home Assistant entities are represented as classes. The most common domains have base classes that allow for easy access to common attributes and functions. These include: 

- BinarySensor
- DeviceTracker
- InputBoolean
- Light
- MediaPlayer
- Person
- Sensor
- Switch

All other domains are inherit simply from `Entity`. The entities are all nested class in their domain class. For example `Lights.LivingRoomLight` is the entity `light.living_room_light`. 

``` csharp
[Automation]
public async Task MyFirstAutomation(Lights.LivingRoomLight livingRoomLight)
```

## Using entities

Entities can be injected as parameter (see above) or in the constructor. Injecting the entity in the constructor is the same as injecting via parameter and adding a `[NoTrack]` attribute.

### State

All entities have the `State` property that contains the latest state of the entity. Specialized entity classes also provide properties to evaluate said state in an easier way.
``` csharp
[Automation]
public async Task MyFirstAutomation(Lights.LivingRoomLight livingRoomLight)
{
    if(livingRoomLight.IsOn)
    {
        // This will happen if livingRoomLight.State == "on" 
    }
}
```

### Methods
The specialized entity classes also provide methods to call services related to that entity.

``` csharp
[Automation]
public async Task MyFirstAutomation(Lights.LivingRoomLight livingRoomLight)
{
    // These two methods are doing the same thing
    await livingRoomLight.TurnOnAsync();

    await _homeAssistantClient.CallServiceAsync("light", "turn_on", new { entityId = livingRoomLight.UniqueId });
}
```

### Attributes
Some attributes are already available as properties. For example `FriendlyName`. To access other attributes, you can use `GetAttributeOrDefault<T>(string attributeName)`.

``` csharp
[Automation]
public async Task MyFirstAutomation(Lights.LivingRoomLight livingRoomLight)
{
    // Get's the 'rgb_color' attribute.
    var color = livingRoomLight.GetAttributeOrDefault<string>("rgb_color");
}
```

## The 'All' entity
Some domains such as 'light' support a special `All` entity that represents all entities of that domain. This entity does not have state but can be used to call services and act on all entities in that domain at once.

``` csharp
[Automation]
public async Task LeaveHome([NoTrack] Lights.All _allLights)
{
    // Turn of lights
    await _allLights.TurnOffAsync();
}
```
The 'All' entity is supported by the following entity types:
- Light
- MediaPlayer

# Next
Take a look at: [Schedules](Schedules)