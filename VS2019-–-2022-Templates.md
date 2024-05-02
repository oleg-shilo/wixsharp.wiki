Wix# comes with various VS2019/2022 project/item templates. They are all packed into Visual Studio Extension - [WixSharp Project Templates](https://marketplace.visualstudio.com/items?itemName=OlegShilo.WixSharpProjectTemplates), which can be downloaded from the Visual Studio Gallery or directly installed from the VS Extension manager.

> Note, the latest version of VS project Templates is targeting new VS project specifications (like for .NET Core projects). The WixSharp nuget packages are designed to work in full with these projects. 

The extension includes 5 project templates. The type of the project is reflected in the temple name. I.e. "WixSharp Managed Setup - Custom UI" is a template for the managed project WixSharp that has source code for all UI dialogs included in the Visual Studio project.
 
![image](https://github.com/oleg-shilo/wixsharp/blob/master/Documentation/wiki_images/ManagedSetup/Visual%20Studio%20Template.png)

_<u>WiX Toolset installation</u>_

Wix# does require WiX binaries (compilers, linkers etc.). Wix# is capable of automatically finding WiX tools only if WiX Toolset is installed. In all other cases, you need to set the environment variable `WIXSHARP_WIXDIR` or `WixSharp.Compiler.WixLocation` to the valid path to the WiX binaries.

WiX binaries can be brought to the built environment by either installing WiX Toolset, downloading Wix# suite or by adding `WixSharp.wix.bin` NuGet package to your project. For bringing WiX Tools from NuGet use `Install-Package WixSharp.wix.bin` command.

### MSI Authoring Steps

It is important to understand what is involved in building the MSI as otherwise it may be quite uneasy to troubleshoot the integration problems associated with the use of NuGet, VS and MSBuild.

Every Wix# VS project is a C# project that defines building an exe. This exe is an "MSI builder", which if executed uses WiX compilers to produce the final msi. Thus your `program.cs` file with `static Main(...)` is a build script that builds msi file. Interestingly enough, in the early releases of WixSharp (e.g. for WiX3) `program.cs` file was executed as a script, not as an application executable. 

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
However, if you run the produced exe (e.g. F5) it in turn will build the desired msi. Instead of running the exe manually every time you can automate it by setting the project post-build event:<br>
![post-build event image](https://github.com/oleg-shilo/wixsharp/blob/master/Documentation/wiki_images/post-build%20event.png)

And the overall building process is below:
![image](https://private-user-images.githubusercontent.com/16729806/278498389-2e287633-6c49-424d-acc9-2862730234dc.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MTQ2MTY0MjQsIm5iZiI6MTcxNDYxNjEyNCwicGF0aCI6Ii8xNjcyOTgwNi8yNzg0OTgzODktMmUyODc2MzMtNmM0OS00MjRkLWFjYzktMjg2MjczMDIzNGRjLnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNDA1MDIlMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjQwNTAyVDAyMTUyNFomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPTg5YzczZTQxNmZlYmZhOWRlNDJjODJmMGM4NzE3ZjEwODBmMDliZDU1NDhiY2ZiYzBjZjA2YjE2MjRiNGE0YWEmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0JmFjdG9yX2lkPTAma2V5X2lkPTAmcmVwb19pZD0wIn0.E82a2Gb7w1UzI11r1IJvua0PmlsODKD8ynWw-1kIa5I)

All Wix# VS samples are composed this way.

_Note, you don't have to set up post-build event manually if you use `WixSharp` Nuget package with Visual Studio. The package installation script does it automatically for you. All proper Wix# Visual Studio project templates also come with the post-build exe execution already scheduled. Though not via the post-build events but rather with *.targets, but that doesn't make any difference for the user._