# Test failed message

# Introduction

Indicates that the test with the name "testname" has failed. Only one TestFailed messages should appear for a given test name.
actual and expected attributes can be used for reporting comparison failure. The values will be used when opening the test in the IDE.

# Details

Test failure message
```xml
    <TestFailed 
        Name="testname"
        Message="failure message"
        Details="message and stack trace"
    />
```
Test failure message full example (with all optional attributes)
```xml
    <TestFailed
        IsAddTimestamp="true"
        FlowId="1"
        Name="testname"
        Message="failure message"
        Details="message and stack trace"
        Actual="actual value"
        Expected="expected value"
    />
```