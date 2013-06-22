# Reports statistic into TeamCity

# Introduction

In TeamCity, it is possible to configure a build script to report statistical data and then display the charts based on the data.


# Details

Reports statistic into TeamCity
```xml
    <ReportBuildStatistic
        Key="Param1"
        Value="12.1"
    />
```
Reports statistic into TeamCity full example (with all optional attributes).
```xml
    <ReportBuildStatistic
        IsAddTimestamp="true"
        FlowId="1"
        Key="Param1"
        Value="12.1"
    />
```
Here is an example to report coverage statistic that are taken from NCoverExplorer xml report file:
```xml
    <XmlRead
    	XPath="/coverageReport/project/@coverage"
    	XmlFileName="full_path_to_ncover_explorer_report.xml">
    	<Output TaskParameter="Value" PropertyName="NCoverCoverage" />
    </XmlRead>
    <ReportBuildStatistic Key="NCoverCoverage" Value="$(NCoverCoverage)"/>
```