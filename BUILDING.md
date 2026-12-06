## Building from Source

### Prerequisites
Install dependencies using winget:
```powershell
winget install -e --id Git.Git
winget install -e --id Microsoft.DotNet.SDK.10
```

### Clone the Repository
```powershell
git clone https://github.com/trparky/Start-Program-at-Startup-without-UAC-Prompt.git
cd .\Start-Program-at-Startup-without-UAC-Prompt\
```

### Restore Required Packages
```powershell
dotnet restore '.\Start Program at Startup without UAC Prompt.sln'
```

### Compile Time
```powershell
dotnet build '.\Start Program at Startup without UAC Prompt.sln' --configuration Release
dotnet publish '.\Start Program at Startup without UAC Prompt\Start Program at Startup without UAC Prompt.vbproj' --configuration Release --runtime win-x64 --self-contained true --output '.\Publish'
```
