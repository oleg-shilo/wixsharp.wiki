With WiX Toolset evolution, there were a few turning points that changed WiX framework dramatically. 

While WiX Knowledge Base resources are the best source of WiX knowledge, WixSharp own evolution reflects accurately the changes in the dev experiences associated with the various WiX versions. After all WixSharp is nothing else but another WiX consumer. The one that just happens to be not a developer but another framework.

--- 

### WiX v3

For years it was the WiX stream that shaped the usability of the framework. v3 is to WiX what v2.7 for Python. 

WixShar integration was smooth. But the usability of the both frameworks were heavily impacted by inheritable limitations of WiX that WiX team opted to fix them in the WiX v4 only (e.g. no EmbedddedUI support when msi is invoked from a bootstrapper). 

---

### WiX v4

This was a significant breaking change compared to v3. The change itself was sound and very beneficial for the dev experience (e.g. compilation speed, alignment with the  modern .NET tools paradigm). WixSharp fully integrated the v4 even though it had to introduce a separate "wix4" stream as the amount of WiX's architectural changes did not allow dynamic switch between wix3 and wix4. This is the reason why you can see on nuget.org the packages named `WixSharp.*` (targeting WiX v3) and  `WixSharp_wix4.*` (targeting WiX v4+).

---

### WiX v6

This was the first version that introduced a WiX's new licensing model. The WiX API change was rather incremental. No impact on WixSharp integration.

---

### WiX v7

This was the first version that started enforcing the new licensing model. The change has broken WixSharp integration as it required the injection of the EULA acceptance attributes (CLI and XML/csproj). Also, at this point of WiX evolution the non-deterministic nature of the dependencies required more flexible WixSharp integration options.

All this led to the following dependency definition model available in WixSharp API starting from v2.13.


#### WiX Toolset

WiX Toolset is distributed as **.NET Tool** via the normal .NET nuget package management mechanizm. 
The version of the toolset is controlled either: 
- system wide (e.g. by installing WiX as a .NET Tool in CI environment)
- locally (for a project folder) by installing the WiX .NET tool locally either manually or by WixSharp during the build:
  ```C#
  WixTools.SetWixVersion(Environment.CurrentDirectory, "7.0.0"); 

  var project = new ManagedProject(...)
  . . .
  ```  
If none is specified, WixSharp will try to locate the toolset (e.g. `wix.exe`) in the well known location(s). 


#### WiX Extensions

WiX extensions are destributed as **.NET Package** via the normal .NET nuget package management mechanizm. 
The version of the extension is controlled by specifying the desired version of the specific extension: 

```c# 
WixExtension.UI.PreferredVersion = "7.0.0";
WixExtension.Http.PreferredVersion = "6.0.2";

var project = ...

```

If none is specified, WixSharp will try to locate the extension in the well known locations (`%userprofile%\.wix\extensions` or `%userprofile%\.nuget\packages`) and pick the highest available version. 

#### WiX DTF Components

DTF components are the secondary WiX compilation tools and dependencies (assemblies) that are distributed as NuGet packages are essential for the msi authoring and MSI runtime behavier. The typical examples are:
- `heat.exe`: a secondary compilation tool
- `WixToolset.Mba.Core.dll`: an assembly that is required for WiX bundle (bootstrapper) to function. <br> </br>
   _Note, these are not WiX extensions but rather ordinary .NET assemblies._

You can control DTF components via `WixTools.WixDtfPackages`

```c#
WixTools.WixDtfPackages = new[]
{
    (package: "WixToolset.Dtf.CustomAction",    version: "6.0.2"),
    (package: "WixToolset.Dtf.WindowsInstaller",version: "6.0.2"),
    (package: "WixToolset.Heat",                version: "*"),
    (package: "WixToolset.Mba.Core",            version: "*")
};

var project = ...
```

If version is specified as `*` the highest version of the package found in the nuget cache will be used.
If none is found then the latest will be downloaded from the NuGet repository. Thus if the NuGet cache does not have the latest publicly available version of the package, you can update the cache with `WixTools.RestoreDtfPackages`.

You do not have to specify `WixTools.WixDtfPackages`. Its default value is already suitable for most of the cases. IE, `WixToolset.Dtf.WindowsInstaller` version is defaulted to the version of the WiX Toolset found. This is because every new version of WiX toolset comes with the new version of this assembly. This it in contrast to `WixToolset.Mba.Core`, which has independent versioning. Thus its latest version is only v4.0.6 even though WiX Toolset valtest version is 7.0.0 (as of Apr 2026).

#### WiX EULA

WixSharp now allows acknowledging the acceptance of WiX EULA according to the WiX team guidance. See https://docs.firegiant.com/wix/osmf/ for details. 

> **_Note,_** _EULA represents the relationship between the user and the WiX Toolset vendor and it is fully managed by the WiX team. Whereas WixSharp only provides a mechanism for acknowledging the EULA in accordance with the WiX team's expectations._

You can facilitate injection of the EULA CLI and csproj attributes, as expected by WiX, by setting `AcceptEulaFor`:

```C#
WixTools.AcceptEulaFor = "wix7"; // should be the first call
WixTools.SetWixVersion(Environment.CurrentDirectory, "7.0.0"); 

var project = new ManagedProject(...)
```
