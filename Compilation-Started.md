# Starts reporting compilation messages

# Introduction

Starts reporting compilation messages using compiler specified. Available since TC 6.0 

# Details

Starts reporting compilation messages
```xml
    <CompilationStarted Compiler="javac"/>
    <ReportMessage Text="compiler output" />
    <ReportMessage Text="compiler error" Status="ERROR"/>
    ...
```