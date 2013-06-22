# Writes progress message into TeamCity log

# Introduction

You can use special progress messages to mark long-running parts in a build script. These messages will be shown on the projects dashboard for corresponding build and on the build results page.


# Details

To log single progress message use:
```xml
    <BuildProgressMessage Message="Message text" />
```
This progress message will be shown until another progress message occurs or until next target starts

Writes progress message into TeamCity log full example (with all optional attributes)
```xml
    <BuildProgressMessage
        IsAddTimestamp="true"
        FlowId="1"
        Message="Message text"
    />
```