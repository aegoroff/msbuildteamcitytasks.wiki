# Test ignore message 

# Introduction

Indicates that the test "testname" is present but was not run (was ignored).

For an ignored test, report the TestIgnored message between corresponding TestStarted and TestFinished messages.
TestIgnored message can be reported without matching TestStarted and TestFinished messages.

# Details

Test ignore
```xml
    <TestIgnored
        Name="testname"
        Message="Ignore comment"
    />
```
Test ignore full example (with all optional attributes)
```xml
    <TestIgnored
        IsAddTimestamp="true"
        FlowId="1"
        Name="testname"
        Message="Ignore comment"
    />
```