Once we create project. we can see below files.

[[Images/NetCoreEmptyTempleteStructure.jpg]]

Now as we are using we have .csproj project file.

### Important Notes

* In DOT NET CORE we don't need to unload .csproj project file to make any changes
* File and folder reference are no longer included in project file
* The File System determines what files and folders belong to project

Let's understand project file content.

[[Images/NetCoreProjectFileContent.jpg]]

As we can see `<TargetFramework>netcoreapp2.2</TargetFramework>`
This specifies target framework for application
To specify target framework we use Target Framework Moniker (TFM)

| NAME           | Abbreviation | TFM           |
|----------------|--------------|---------------|
| .NET Framework | net          | net451        |
| .NET Framework | net          | net472        |
| .NET Core      | netcoreapp   | netcoreapp1.0 |
| .NET Core      | netcoreapp   | netcoreapp2.0 |
