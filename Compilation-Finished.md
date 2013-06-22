# Finishes reporting compilation messages

# Introduction

Finishes reporting compilation messages using compiler specified. Available since TC 6.0 

# Details

Finishes reporting compilation messages
```xml
    ...
    <ReportMessage Text="compiler output" />
    <ReportMessage Text="compiler error" Status="ERROR"/>
    <CompilationFinished Compiler="javac"/>
```