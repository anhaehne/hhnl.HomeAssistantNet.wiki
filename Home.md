# Requirements

## Architecture
Docker on `linux/amd64` or `linux/arm64`. If you want to run this on a raspberry pi (4 or 3) make sure you've installed the 64bit version of your operating system.

## Diskspace

| Component     | Size          |
| ------------- | ------------- |
| Docker image  | 761MB         |
| Source code  | ~ 10MB  |
| Deployed app | ~ 5MB |

# How to install
1. Add `https://github.com/anhaehne/hhnl.HomeAssistantNet` to your repositories under `Supervisor > Add-on Store > 3 dots top right > Repositories`
2. Click the Add-on named `C#` and install it. (This can currently take some time since the application is build during this process. Later releases will include a pre build application.)
3. Start the Add-on
4. You have to make your config folder accessable. This can be achieved with a network share. An `Samba share` Add-on is available in the Add-on Store. 

## Setup development environment
### NOTE: You need the .net 6 SDK. See: https://dotnet.microsoft.com/download/dotnet/6.0

Open the project source folder in the config folder `\\<your-homeassistant-host>\config\c-sharp-for-homeassistant\source\`. If the folder doesn't exist make sure you have started the Add-on. 

Some IDE's have trouble opening repositories from a network path. In windows you can mount the path as network drive as a workaround.

![Image showing the content of the source directory when first started. Contains the files CS4HA.csproj, DemoAutomations.cs and Startup.cs.](https://github.com/anhaehne/hhnl.HomeAssistantNet/blob/main/c_sharp_for_home_assistant/docs/images/intial-source-folder.png?raw=true "Initial source folder")

To develop locally we have to provide the Home Assistant hostname/ip, an access token and the supervisor endpoint (This is not the Home Assistant Supervisor). To not store these in plain text we can use [UserSecrets](https://docs.microsoft.com/en-us/aspnet/core/security/app-secrets?view=aspnetcore-5.0&tabs=windows). The project file already contains a UserSecretsId so we can just add the secrets. Open a command prompt in that folder and execute the following commands:

`dotnet user-secrets set "HOME_ASSISTANT_API" "http://<home-assistant-ip>:8123/"`

`dotnet user-secrets set "SUPERVISOR_TOKEN" "<your-access-token>"`

`dotnet user-secrets set "SupervisorUrl" "http://<home-assistant-ip>:20777"`

To create an access token, go to your Home Assistant profile, scroll all the way down to 'Long-Lived Access Token' and click 'Create Token'.

If you now open the project and build for the first time, the Home Assistant entities are fetched and classes generated.

![Autocompletion showing generated entity classes.](https://github.com/anhaehne/hhnl.HomeAssistantNet/blob/main/c_sharp_for_home_assistant/docs/images/entity-auto-completion-example.png?raw=true "Autocompletion showing generated entity classes")

If this didn't work, check your build output for errors.

## Deploy Changes
Once you have saved your changes and tested them locally, you can deploy them by going to the Home Assistant Add-on UI and click `Build & Deploy`
![Part of the add on ui showing the build and deploy button in the top right corner.](https://github.com/anhaehne/hhnl.HomeAssistantNet/blob/main/c_sharp_for_home_assistant/docs/images/build-and-deploy.png?raw=true "Build and deploy button location")

Pressing the button will disconnect all connected automation hosts and start the build. Once the build is finished the new version will be started and your changes are deployed. If the build fails you can check the log in the Add-on log. Displaying the build log in the UI is a planned feature.

# Next 
Take a look at: [Automations](Automations)