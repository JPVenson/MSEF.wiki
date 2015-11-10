# How to Install and Setup the MSEF:

## Step 1

https://www.nuget.org/packages/MSEF/
Download via Nutget Package. If you are using the command line type:

`PM> Install-Package MSEF`

else search for MSEF

## Step 2

Call 

`ServicePoolFactory.CreatePool()`

in you'r executable as soon as possible. You can wrap it into a `Task` if necessary.

## Step 3

Create a DLL called (Name is just Semantic sugar) *.Contracts.dll where * is your application common name. Inside this DLL Extend the `IService` interface for your Business logic. All shared Definitions that must be known to all of your DLL's should be located here, there must be no direct connection between each Dll. 

## Step 4

Implement your interface and mark it for export by using the `ServiceExportAttribute`. 

## Step 5

Ensure that all DLL's are compiled into the same folder as the Startup Project. To enforce this set the Output path of each DLL you use, to the same path like 
`..\..\..\..\bin\VS Output\`
This will ensure that the MSEF can find all corresponding DLL's