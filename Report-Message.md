# Reports messages for build log

# Introduction

You can report custom messages for build log


# Details

Report message using NORMAL status (default)
```xml
    <ReportMessage Text="Message text" />
```
Report message using status specified 
```xml
    <ReportMessage
        Status="WARNING"
        Text="Message text"
    />
```
Report message using status and error details specified (only ERROR mode)
```xml
    <ReportMessage
        Status="ERROR"
        ErrorDetails="Error details"
        Text="Message text"
    />
```
Report message full example (with all optional attributes)
```xml
    <ReportMessage
        IsAddTimestamp="true"
        FlowId="1"
        Status="ERROR"
        ErrorDetails="Error details"
        Text="Message text"
    />
```