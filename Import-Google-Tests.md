# Imports Google tests (http://code.google.com/p/googletest/) results in xml format into TC

# Introduction

This task has been created because Google unit test framework (http://code.google.com/p/googletest/) is not supported by TeamCity directly but TC has an excellent feature to integrate any test framework so this task helps do that. **2.2 version supports only TeamCity 6.5 and higher**. Use 2.1 for previous TeamCity versions.

# Details

Runs tests and imports test results into TeamCity
```xml
    <Exec
           Command="TestExecutable.exe --gtest_output=xml:"
           Timeout="30000"
           IgnoreExitCode="true"
    />
    <ImportGoogleTests
           TestResultsPath="$(MSBuildProjectDirectory)\TestExecutable.xml"
    />
```
Runs tests and imports test results into TeamCity continues script excecution in case of failed tests
```xml
    <Exec
           Command="TestExecutable.exe --gtest_output=xml:"
           Timeout="30000"
           IgnoreExitCode="true"
    />
    <ImportGoogleTests
           ContinueOnFailures="true"
           TestResultsPath="$(MSBuildProjectDirectory)\TestExecutable.xml"
    />
```
Runs tests and imports test results into TeamCity using verbose output and failure result if no data produced on execution
```xml
    <Exec
        Command="TestExecutable.exe --gtest_output=xml:"
        Timeout="30000"
        IgnoreExitCode="true"
    />
    <ImportGoogleTests
        TestResultsPath="$(MSBuildProjectDirectory)\TestExecutable.xml"
        WhenNoDataPublished="error"
        Verbose="true"
    />
```