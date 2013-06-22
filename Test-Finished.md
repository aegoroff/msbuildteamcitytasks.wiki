# Test finish message

# Introduction

Indicates that test has been finished.

# Details

Finishes a test
```xml
    <TestFinished Name="test.name" Duration="1.0" />
```
Finishes a test full example (with all optional attributes)
```xml
    <TestFinished
        IsAddTimestamp="true"
        FlowId="1"
        Name="test.name"
        Duration="1.0"
    />
```