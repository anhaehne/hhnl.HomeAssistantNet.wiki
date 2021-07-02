# Automations

Automations are written in code and allow you to interact with Home Assistant. 
These automations are just code, you can of cause do whatever is possible in .net.

Automations are all methods that:
- Are decorated with the `AutomationAttribute`
- Are `public` and non `static`
- Are declared in `class` that is not static
- Return either `Task` or `void`

Allowed parameters are entity classes and `CancellationToken`.

``` csharp
using hhnl.HomeAssistantNet.Shared.Automation;
using Microsoft.Extensions.Logging;

namespace CS4HA
{
    public class DemoAutomations 
    {
        private ILogger<DemoAutomations> _logger;

        public DemoAutomations(ILogger<DemoAutomations> logger)
        {
            _logger = logger;
        }

        [Automation(runOnStart: true)]
        public void MyFirstAutomation(HomeAssistant.Entities.SunSun sun)
        {
            _logger.LogInformation($"Hello world. The sun is {sun.State}");
        }
    }
}
```

## Automation triggers

There are multiple triggers that cause automations to be executed.
### An entity changed
When an entity is requested as parameter, the automation is executed every time the entity changes. This includes not only the state of the entity but also the attributes.

``` csharp
[Automation]
public async Task MyFirstAutomation(Entities.SunSun sun)
{
    // This automation will be called every time the sun entity changes.
    _logger.LogInformation($"Hello world. The sun is {sun.State}");
}
```

To prevent this behavior you can add an `[NoTrack]` attribute to the parameter. This is useful if you only want to change said entity.

``` csharp
[Automation]
public async Task MyFirstAutomation([NoTrack]Entities.SunSun sun, Lights.LivingRoom livingRoomLight)
{
    // This automation will only trigger when the livingroom light changes since the sun entity is not tracked.
    _logger.LogInformation($"Hello world. The sun is {sun.State}");
}
```

### Startup 
The automation attribute allows to specify that the automation should be executed once the automation hosts starts. 

``` csharp 
[Automation(runOnStart: true)]
public async Task MyFirstAutomation(Entities.SunSun sun)
```

### Schedules

You can specify schedules to run your automations. See: [Schedules](../Schedules)

### Manual

In the Home Assistant Add On user interface you can trigger automations manually. This is helpful when debugging automations which would otherwise run infrequently.

### Scripts and Service - Planned Feature
Triggers based on scripts being executed and services being called are currently not supported.

## Cancellation
Automations can support cancellation by using the `CancellationToken` that can be provided as parameter. This is recommended for long running automations.

``` csharp
[Automation]
public async Task MyFirstAutomation(CancellationToken ct)
{
    while(!ct.IsCancellationRequested)
    {
        _logger.LogInformation($"Still running ...");
        await Task.Delay(200, ct);
    }
}
```

Alternatively the `CancellationToken` can be accessed through the `AutomationRunContext`.

Example: `AutomationRunContext.Current.CancellationToken`

## ReentryPolicy
You can specify what should happen when an automation that is still running is triggered again.

The policy is specified in the Automation attribute. The default is `ReentryPolicy.Queue`.

``` csharp 
[Automation(reentryPolicy: ReentryPolicy.Discard)]
public async Task MyFirstAutomation(Entities.SunSun sun)
```


The following policies are supported: 

- `ReentryPolicy.Queue`: Will queue the execution and wait for the previous execution to complete.
- `ReentryPolicy.Discard`: Will discard the new execution.
- `ReentryPolicy.CancelPrevious`: Will queue the execution and tries to cancel the previous one.
- `ReentryPolicy.Allow`: Will run the automation without checking for previous execution.

### Notes:
- `ReentryPolicy.CancelPrevious` only works when the automation supports cancellation. Otherwise it is basically the same as `ReentryPolicy.Queue`.
- `ReentryPolicy.Allow` is the only way the same automation can run in parallel. This can cause unexpected behavior and you are responsible for synchronization.
- `ReentryPolicy.CancelPrevious` and `ReentryPolicy.Queue` will only ever queue one execution. If an execution is already queued, the next execution triggered will simply be discarded. 

# Next
Take a look at: [Entities](../Entities)