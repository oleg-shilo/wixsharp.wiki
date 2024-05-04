Wix# comes with various VS2019/2022 project/item templates. They are all packed into Visual Studio Extension - [WixSharp Project Templates](https://marketplace.visualstudio.com/items?itemName=OlegShilo.WixSharpProjectTemplates), which can be downloaded from the Visual Studio Gallery or directly installed from the VS Extension manager.

The extension includes multiple project templates. The type of the project is reflected in the temple name. I.e. "WixSharp Managed Setup - Custom UI" is a template for the managed project WixSharp that has source code for all UI dialogs included in the Visual Studio project.
 
![image](https://github.com/oleg-shilo/wixsharp/blob/master/Documentation/wiki_images/ManagedSetup/Visual%20Studio%20Template.png)

_<u>WiX Toolset installation</u>_

Wix# does require WiX binaries (compilers, linkers etc.). Wix# is capable of automatically finding WiX tools only if WiX Toolset is installed. In all other cases, you need to set the environment variable `WIXSHARP_WIXDIR` or `WixSharp.Compiler.WixLocation` to the valid path to the WiX binaries.

**_WiX 3_**<br>
WiX binaries can be brought to the built environment by either installing WiX Toolset, downloading Wix# suite or by adding `WixSharp.wix.bin` NuGet package to your project. For bringing WiX Tools from NuGet use `Install-Package WixSharp.wix.bin` command.

**_WiX 4_**<br>
The binaries need to be installed as .NET Tool:

```
dotnet tool install --global wix
```  

### MSI Authoring Steps

It is important to understand what is involved in building the MSI as otherwise it may be quite uneasy to troubleshoot the integration problems associated with the use of NuGet, VS and MSBuild.

Every Wix# VS project is a C# project that defines and builds an exe. This exe is an "MSI builder", which executes WiX compilers to produce the final msi. Thus your `program.cs` file with `static Main(...)` is a build script that builds msi file. Interestingly enough, in the early releases of WixSharp (e.g. for WiX3) `program.cs` file was executed as a script, not as an application executable. 

Thus if you just create manually a simple ConsoleApp project with the Wix# code (as below) and compile it it will build an exe but not msi.

```C#
class Script
{
    static public void Main()
    {
        var project = new Project("CustomActionTest",
                new ManagedAction("MyAction", Return.check, 
                                   When.After, Step.InstallInitialize, 
                                   Condition.NOT_Installed));

        project.BuildMsi();
    }
}

public class CustomActions
{
    [CustomAction]
    public static ActionResult MyAction(Session session)
    {
        MessageBox.Show("Hello World!");
        return ActionResult.Success;
    }
}
```

However, if you run the produced exe (e.g. F5) it in turn will build the desired msi. 

Thus building MSI involves these two steps:

- Compiling your build script (console application project) containing the C# code defining your setup (Project or ManagedProject).
- Executing your compiled build script as a VS post-build event. This will produce the msi file.

And the overall building process is below:
![image](https://private-user-images.githubusercontent.com/16729806/278498389-2e287633-6c49-424d-acc9-2862730234dc.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MTQ2MTY0MjQsIm5iZiI6MTcxNDYxNjEyNCwicGF0aCI6Ii8xNjcyOTgwNi8yNzg0OTgzODktMmUyODc2MzMtNmM0OS00MjRkLWFjYzktMjg2MjczMDIzNGRjLnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNDA1MDIlMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjQwNTAyVDAyMTUyNFomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPTg5YzczZTQxNmZlYmZhOWRlNDJjODJmMGM4NzE3ZjEwODBmMDliZDU1NDhiY2ZiYzBjZjA2YjE2MjRiNGE0YWEmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0JmFjdG9yX2lkPTAma2V5X2lkPTAmcmVwb19pZD0wIn0.E82a2Gb7w1UzI11r1IJvua0PmlsODKD8ynWw-1kIa5I)

Note, instead of running the exe manually every time VS project template automates it by setting the project post-build event scheduled in the project file. 

#### Post-build event and build context

The post-build event contains three important instructions:

1. Sets the current directory to the VS project directory. Required for WiX compilers.
2. Sets environment variable `ide`. Required for WixSharp.
3. Executes the compiled build script. 

_Project file (*.csproj):_
```xml
  <Target Name="PostBuild" AfterTargets="PostBuildEvent">
    <Exec Command="cd .\&#xD;&#xA;set ide=true&#xD;&#xA;&quot;$(TargetPath)&quot;" />
  </Target>
```

_Project properties dialog:_

![image](https://github.com/oleg-shilo/wixsharp/assets/16729806/e11e6c23-5b2d-404a-a5dc-b43987856c95)

If you need to use MSBuild context in your build script pass it to the build script as a CLI argument:

![image](https://github.com/oleg-shilo/wixsharp/assets/16729806/78c251bb-12e8-4599-89e0-4985fc488b27)

And then in the build script use the argument as you wish:

```C#
static void Main(string[] args)
{
    var myArg = args.FirstOrDefault(x=>x.StartsWith("-myArg"))?.Split(':').Last();
```

If for whatever reason, you want to disable building the msi and focus on troubleshooting/building the build script executable then you can simply temporarily disable the post-build event as you would do it in any VS project.