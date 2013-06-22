# Setting build status

# Introduction

To fail a build directly from the build script, a build problem should be reported. Build problems appear on the build results page and also affect the build status text.


# Details

Prior to TeamCity 7.1, this service message could have been used for changing build status to failed. However since TeamCity 7.1 buildProblem service message should be used for that.

Description - (mandatory) a human-readable plain text describing the build problem. By default description appears in the build status text and in the list of build's problems. Limited to 4000 symbols, will be truncated if exceeds.

Identity - (optional) a unique problem instance id. Different problems should have different id, same problems - same id. Shouldn't change throughout builds if the same problem occurs, e.g. the same compilation error. Should be a valid Java id up to 60 characters. If omitted, identity is calculated based on description text.

Reports build problem using description specified 
```xml
    <BuildProblem Description="Something nasty happend" />
```
Reports build problem full example (with all optional attributes) 
```xml
    <BuildProblem 
        Description="Something nasty happend" 
        IsAddTimestamp="true"
        FlowId="1"
        Identity="tests"
    />
```