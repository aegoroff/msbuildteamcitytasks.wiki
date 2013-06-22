# Setting build parameter

# Introduction

By using dedicated service message in your build script, you can dynamically update some build parameters right from a build step, so that following build steps will run with modified set of build parameters.

# Details

When specifying a build parameter's name, mind the prefix: 
- **system** for system properties.
- **env** for environment variables.
- no prefix for configuration parameter.

[Read more about build parameters and their prefixes](http://confluence.jetbrains.net/display/TCD7/Configuring+Build+Parameters)
 
The changed build parameters will also be available in dependent builds as %dep.*% properties.

Sets build parameter "n1"
```xml
    <SetParameter Name="n1" Value="value" />
```
Sets build parameter "n1" full example (with all optional attributes)
```xml
    <SetParameter
        IsAddTimestamp="true"
        FlowId="1"
        Name="n1"
    	Value="v1"
    />
```
Sets environment variable VAR1
```xml
    <SetParameter Name="env.VAR1" Value="value" />
```
Sets system property prop1
```xml
    <SetParameter Name="system.prop1" Value="value" />
```