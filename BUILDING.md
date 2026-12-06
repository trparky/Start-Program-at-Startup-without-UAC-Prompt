# Building and publishing

This Visual Basic Windows Forms application targets .NET 10 and Windows 10 version 2004 or newer. Open the solution in a Visual Studio version that supports .NET 10, or use the .NET 10 SDK from PowerShell.

Build a test copy:

```powershell
dotnet build '.\Start Program at Startup without UAC Prompt.sln' --configuration Debug
```

Publish a self-contained Windows x64 release:

```powershell
dotnet publish '.\Start Program at Startup without UAC Prompt\Start Program at Startup without UAC Prompt.vbproj' `
  --configuration Release `
  --runtime win-x64 `
  --self-contained true `
  -p:SatelliteResourceLanguages=en `
  --output '.\publish\win-x64'
```

Distribute the entire publish folder. The EXE alone does not include the application DLL, configuration files, dependencies, or the .NET runtime.

Before releasing, test on Windows: create and edit a scheduled task, run it through a shortcut, export and import tasks, reopen the app to confirm settings persist, and exercise the app's update flow. The update flow still downloads the existing .NET Framework 4.8.1 updater.
