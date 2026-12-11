# ConfigCat SDK for Unreal Engine

ConfigCat SDK for Unreal Engine provides easy integration for your application to [ConfigCat](https://configcat.com).

## Getting started

### 1. Install the ConfigCat plugin
Via [Unreal Marketplace](https://www.unrealengine.com/marketplace/product/e142293a397d4ce4bf6a1f3053a2316d)

Via [GitHub](https://github.com/configcat/unreal-engine-sdk/releases)

- Create a `Plugins` folder in the root folder of your project (where the `.uproject` file is located).
- Download the latest archive from the [Releases page](https://github.com/configcat/unreal-engine-sdk/releases).
- Unzip the content inside the `Plugins` folder.

### 2. Enable the ConfigCat plugin

Then navigate to `Edit -> Plugins` in the Unreal Editor, enable the `ConfigCat` plugin and restart the editor.

### 3. Go to the <a href="https://app.configcat.com/sdkkey" target="_blank">ConfigCat Dashboard</a> to get your _SDK Key_
![SDK-KEY](https://raw.githubusercontent.com/ConfigCat/.github/master/media/dashboard-sdk-key.png "SDK-KEY")

### 4. Set your _SDK Key_ in the project settings
Navigate to `Edit -> Project Settings -> Feature Flags -> ConfigCat` and fill in the `Sdk Key` field.

### 5. Add the ConfigCat dependency to your `.Build.cs` file
This step is only required if you use the SDK from C++.
```csharp
PrivateDependencyModuleNames.AddRange(new string[]
{
    "ConfigCat"
});
```

### 6. Get your setting value
In C++:
```cpp
#include "ConfigCatSubsystem.h"

UConfigCatSubsystem* ConfigCat = UConfigCatSubsystem::Get(this);

bool bIsMyAwesomeFeatureEnabled = ConfigCat->GetBoolValue(TEXT("isMyAwesomeFeatureEnabled"), false);
if (bIsMyAwesomeFeatureEnabled)
{
    DoTheNewThing();
}
else
{
    DoTheOldThing();
}
```

In Blueprints, use the `Get Value` nodes of the `ConfigCat Subsystem`. See the [ConfigCat Docs](https://configcat.com/docs/sdk-reference/unreal/) for Blueprint examples.

## Getting user-specific setting values with targeting
This feature allows you to get different setting values for different users in your application by passing a [User Object](https://configcat.com/docs/targeting/user-object/) to the `Get Value` functions.

Read more about targeting [here](https://configcat.com/docs/advanced/targeting/).

## User Object
Percentage and targeted rollouts are calculated by the user object passed to the configuration requests.
The user object must be created with a **mandatory** identifier parameter which uniquely identifies each user:
```cpp
auto User = UConfigCatUserWrapper::CreateUser(TEXT("#USER-IDENTIFIER#"));

bool bIsMyAwesomeFeatureEnabled = ConfigCat->GetBoolValue(TEXT("isMyAwesomeFeatureEnabled"), false, User);
if (bIsMyAwesomeFeatureEnabled)
{
    DoTheNewThing();
}
else
{
    DoTheOldThing();
}
```

## Sample/demo apps
* [Sample Unreal Engine app](https://github.com/configcat-labs/configcat-unreal-fps-sample)

## Polling modes
The ConfigCat SDK supports 3 different polling strategies to fetch feature flags and settings from the ConfigCat CDN. Once the latest data is downloaded, it is stored in the cache, then the SDK uses the cached data to evaluate feature flags and settings. Read more about polling modes and how to use them at [ConfigCat Docs](https://configcat.com/docs/sdk-reference/unreal/#polling-modes).

## External libraries
The underlying ConfigCat C++ SDK uses these wonderful libraries: [hash-library](https://create.stephan-brumme.com/hash-library), [nlohmann-json](https://github.com/nlohmann/json), [z4kn4fein-semver](https://github.com/z4kn4fein/cpp-semver).

## Need help?
If you need help using this SDK, feel free to contact the ConfigCat Staff at [https://configcat.com](https://configcat.com). We're happy to help.

## Contributing
Contributions are welcome. For more info please read the [Contribution Guideline](CONTRIBUTING.md).

## About ConfigCat
ConfigCat is a feature flag and configuration management service that lets you separate releases from deployments. You can turn your features ON/OFF using <a href="https://app.configcat.com" target="_blank">ConfigCat Dashboard</a> even after they are deployed. ConfigCat lets you target specific groups of users based on region, email or any other custom user attribute.

ConfigCat is a <a href="https://configcat.com" target="_blank">hosted feature flag service</a>. Manage feature toggles across frontend, backend, mobile, desktop apps. <a href="https://configcat.com/launchdarkly-vs-configcat" target="_blank">Alternative to LaunchDarkly</a>. Management app + feature flag SDKs.

- [Official ConfigCat SDKs for other platforms](https://github.com/configcat#-official-open-source-sdks)
- [Documentation](https://configcat.com/docs)
- [Blog](https://configcat.com/blog)
