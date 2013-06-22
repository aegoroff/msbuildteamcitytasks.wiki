# Block closing message

# Introduction

Block closing message. Blocks are used to group several messages in the build log.

# Details

Closes block
```xml
    <BlockClose Name="b1" />
```
Closes block full example (with all optional attributes)
```xml
    <BlockClose
           IsAddTimestamp="true"
           FlowId="1"
           Name="b1"
    />
```