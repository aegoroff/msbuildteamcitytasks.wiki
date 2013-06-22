# Runs Google test (http://code.google.com/p/googletest/) executable and integrate results into TC

# Introduction

This task helps to run Google test executable and integrate tests' results into TC without any additional step (Exec task) as by using ImportGoogleTests task. Available since version 1.1. **2.2 version supports only TeamCity 6.5 and higher**. Use 2.1 for previous TeamCity versions.

# Details

Runs tests and imports test results into TC
```xml
    <RunGoogleTests
    	TestExePath="TestExecutable.exe"
    />
```
Runs tests and waits 30 seconds the tests to complete
```xml
    <RunGoogleTests
    	ExecutionTimeoutMilliseconds="30000"
    	TestExePath="TestExecutable.exe"
    />
```
Runs tests and continues script excecution in case of failed tests
```xml
    <RunGoogleTests
    	ContinueOnFailures="true"
    	TestExePath="TestExecutable.exe"
    />
```
Runs tests and suppress pop-ups caused by exceptions
```xml
    <RunGoogleTests
    	CatchGtestExceptions="true"
    	TestExePath="TestExecutable.exe"
    />
```
Runs tests including all disabled tests too
```xml
    <RunGoogleTests
    	RunDisabledTests="true"
    	TestExePath="TestExecutable.exe"
    />
```
Runs only tests which named are matched to the filter specified.
```xml
    <RunGoogleTests
    	TestFilter="SpecialTest*"
    	TestExePath="TestExecutable.exe"
    />
```