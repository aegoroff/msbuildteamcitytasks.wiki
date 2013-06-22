# Manually configures .NET coverage processing using PartCover tool.

# Introduction

Since TeamCity 5.1 you can alternatively configure .NET coverage processing by means of service messages. This can be helpful, if you use a runner different from MSBuild, NAnt or Visual Studio (sln) runner, for example, Rake runner, or if you run NUnit tests via test launcher other than TeamCity NUnit Test Launcher. This task helps you to configure .NET coverage processing using PartCover tool (http://partcover.blogspot.com/). See http://confluence.jetbrains.net/display/TCD5/Manually+Configuring+Reporting+Coverage


# Details

Configures .NET coverage processing using PartCover tool
```xml
    <PartCoverReport
        XmlReportPath="D:\project\partcover.xml"
    />
```
Configures .NET coverage processing using PartCover tool and xslt transformation rules 
```xml
    <PartCoverReport
        ReportXslts="file.xslt=>generatedFileName.html;file1.xslt=>generatedFileName1.html"
        XmlReportPath="D:\project\partcover.xml"
    />
```	