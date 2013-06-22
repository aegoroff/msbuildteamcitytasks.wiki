# Runs code coverage using PartCover tool (http://partcover.blogspot.com/) and exports results into TC.

# Introduction

Since TeamCity 5.1 you can alternatively configure .NET coverage processing by means of service messages. This can be helpful, if you use a runner different from MSBuild, NAnt or Visual Studio (sln) runner, for example, Rake runner, or if you run NUnit tests via test launcher other than TeamCity NUnit Test Launcher. This task helps you to run .NET coverage processing using PartCover tool (http://partcover.blogspot.com/) and export it's results into TeamCity.


# Details

Working example of code coverage using PartCover and imports test results into TC
```xml
    <RunPartCoverage
        ToolPath='C:\Program Files\Gubka Bob\PartCover .NET 2.3'
        TargetPath='C:\Program Files\NUnit 2.5.2\bin\net-2.0\nunit-console.exe'
        XmlReportPath='$(MSBuildProjectDirectory)\partcover.xml'
        TargetArguments="$(MSBuildProjectDirectory)\Tests\bin\$(Configuration)\Tests.dll"
        Includes='[MSBuild.TeamCity.Tasks]*'
        ReportXslts='C:\Program Files\Gubka Bob\PartCover .NET 2.3\xslt\Report By Class.xslt=>CoverageSummary.html'
    />
```