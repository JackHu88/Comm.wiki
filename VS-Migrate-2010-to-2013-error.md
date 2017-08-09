__Visual Studio needs to make non-functional changes to this project in order to enable the project to open in this version and Visual Studio 2010 SP1 without impacting project behavior.__

https://stackoverflow.com/questions/14565528/visual-studio-needs-to-make-non-functional-changes-to-this-project

Edit .csproj file add following nodes to <PropertyGroup> node.

```
<ProjectMode>SharePointCustomization</ProjectMode>
<TargetOfficeVersion>15.0</TargetOfficeVersion>
<FileUpgradeFlags>0</FileUpgradeFlags>
<UpgradeBackupLocation>C:\Projects\Project\Backup1\ProjectName\</UpgradeBackupLocation>
<OldToolsVersion>4.0</OldToolsVersion>
```

### The project file .csproj has been moved, renamed or is not on your computer

Open the .sln (solution) file and check the path to the project in there. It may be pointing to the wrong location or wrong name
