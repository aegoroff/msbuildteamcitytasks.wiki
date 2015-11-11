# List of project versions

# Version 2.6.73 (11.11.2015)

1. #10 Documentation shortcut in MSBuild TeamCity Tasks shortcut folder isn't deleted on upgrade fixed
1. #18 .NET 4.5 runtime requirement
1. #19 xNunit framework for unit testing
1. Option not to report OpenCover statistic into teamcity


# Version 2.5.49 (14.10.2015)

1. VS 2013 Style help.
1. Building on appveyor.com
1. Run OpenCover task improvements

This release can be downloaded from https://github.com/aegoroff/msbuildteamcitytasks/releases/tag/v2.5.49.0

# Version 2.4.1 (01.01.2014)

1. findBugsHome attrubute for the [[Import Data]] task added (if importing Find Bugs report)
1. Оbsolete RunPartCoverage task removed
1. Support verbose, parseOutOfDate and whenNoDataPublished attributes in [[Import Data]], [[Import Google Tests]] tasks added

This release can be downloaded from https://github.com/aegoroff/msbuildteamcitytasks/releases/tag/v2.4.1

# Version 2.4 (22.06.2013)

1. New task [[Build Problem]] (available since TC 7.1. Prior to TeamCity 7.1, this service message could have been used for changing build status to failed.)
1. Various refactorings and fixes
1. Visual Studio 2010 help file visual style

# Version 2.3 (22.02.2012)

1. New task [[Set Parameter]]
1. Migration to .NET 4.0

# Version 2.2 (28.05.2011)

1. New report types from TeamCity 6.5 supported

# Version 2.1 (08.02.2011)

Issue #9 Implemented: Introduced new tasks

1. [[Test Started]]
1. [[Test Finished]]
1. [[Test Suite Started]]
1. [[Test Suite Finished]]
1. [[Test Std Out]]
1. [[Test Std Err]]
1. [[Test Ignored]]
1. [[Test Failed]]

# Version 2.0 (11.12.2010)

1. Cosmetics and more testing in real environment without any fault

# Version 2.0 beta (17.10.2010)

1. New tasks that enables/disables service messages processing (available since TC 6.0) (See issue #7)
1. New tasks that report compilation messages (available since TC 6.0) (See issue #8)
1. Many internal code refactorings

# Version 2.0 alpha (14.09.2010)

1. Migration to .NET Framework 3.5 (2.0 is not supported)
1. Internal namespaces refactoring
1. Internal code refactorings using .NET 3.5 new features like LINQ etc.
1. More unit tests to improve quality

# Version 1.1

1. New task [[Run Google Tests]]
1. New task [[Cover3 Report]]
1. New task [[Cover3 Report]]
1. New task [[Part Cover Report]]
1. New task [[Run Part Coverage]]
1. Code coverage improvements

# Version 1.0

First public version