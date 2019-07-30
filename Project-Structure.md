Once we create project. we can see below files.

[[Images/NetCoreEmptyTempleteStructure.jpg]]

Now as we are using we have .csproj project file.

### Important Notes

* In DOT NET CORE we don't need to unload .csproj project file to make any changes
* File and folder reference are no longer included in project file
* The File System determines what files and folders belong to project

Let's understand project file content.

[[Images/NetCoreProjectFileContent.jpg]]

## DOT NET CORE Target Framework

`<TargetFramework>netcoreapp2.2</TargetFramework>` specifies target framework for application.

**To specify target framework we use Target Framework Moniker (TFM)**

| NAME           | Abbreviation | TFM           |
|----------------|--------------|---------------|
| .NET Framework | net          | net451        |
| .NET Framework | net          | net472        |
| .NET Core      | netcoreapp   | netcoreapp1.0 |
| .NET Core      | netcoreapp   | netcoreapp2.0 |

## DOT NET CORE Hosting Model

`<AspNetCoreHostingModel></AspNetCoreHostingModel>`  specifies hosting model for application.

**Below options we can use for hosting model.**
* InProcess
  * Application is hosted inside the IIS worker process
  * There is **only one web server**
  * Process name is w3wp.exe OR iisexpress.exe
  * From performance standpoint, InProcess hosting is better than OutOfProcess hosting
  * `<AspNetCoreHostingModel>InProcess</AspNetCoreHostingModel>`  specifies hosting model for application.

* OutOfProcess
  * Kestral can be used as the internet facing server.
  * There is **two web server**
  * Process name is dotnet.exe
  * Penalty of proxying requests between internal and external web server
  * `<AspNetCoreHostingModel>OutOfProcess</AspNetCoreHostingModel>`  specifies hosting model for application.

To check which process is running (web server)
**`System.Diagnostics.Process.GetCurrentProcess().ProcessName`**





