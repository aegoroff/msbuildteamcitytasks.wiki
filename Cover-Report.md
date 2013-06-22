# Manually configures .NET coverage processing using NCover 1.x tool.

# Introduction

Since TeamCity 5.1 you can alternatively configure .NET coverage processing by means of service messages. This can be helpful, if you use a runner different from MSBuild, NAnt or Visual Studio (sln) runner, for example, Rake runner, or if you run NUnit tests via test launcher other than TeamCity NUnit Test Launcher. This task helps you to configure .NET coverage processing using NCover 1.x tool. See http://confluence.jetbrains.net/display/TCD5/Manually+Configuring+Reporting+Coverage


# Details

Configures .NET coverage processing using NCover 1.x tool
```xml
    <NCoverReport
           NCoverExplorerPath="C:\Program Files\NCoverExplorer"
           XmlReportPath="D:\project\ncover.xml"
    />
```	
Configures .NET coverage processing using NCover 1.x tool full example 
```xml
    <NCoverReport
           NCoverExplorerPath="C:\Program Files\NCoverExplorer"
           XmlReportPath="D:\project\ncover.xml"
           Arguments="arguments"
           ReportType="ModuleClassFunctionSummary"
           ReportOrder="0"
    />
```
ReportType property can accept following values: **None**, **ModuleSummary**, **ModuleNamespaceSummary**, **ModuleClassSummary**, **ModuleClassFunctionSummary**, **ModuleClassFunctionSummary**

ReportOrder property can be:
- 0 = Name
- 1 = ClassLine
- 2 = CoveragePercentageAscending
- 3 = CoveragePercentageDescending
- 4 = UnvisitedSequencePointsAscending
- 5 = UnvisitedSequencePointsDescending
- 6 = VisitCountAscending
- 7 = VisitCountDescending
- 8 = FunctionCoverageAscending
- 9 = FunctionCoverageDescending