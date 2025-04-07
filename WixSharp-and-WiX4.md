> [!NOTE]  
> - WiX 4.0 introduced the new model for the MSI build toolchain (e.g. distribution of WiX compilers as .NET Tools packages). WixSharp capitalizes on this model by automatically targeting even the future versions of WiX tools present in the build environment. The WixSharp WiX4 codebase releases targeting WiX 4.0 work seamlessly with later WiX releases (e.g. WiX 5.0).

> [!NOTE]  
> WiX Toolset version 3 is no longer actively maintained by the WiX team. The latest release, WiX v3.14.1, was provided to address specific vulnerabilities, with a strong recommendation to upgrade to WiX v4.0 or later. 
> [GitHub](https://github.com/wixtoolset/wix3/releases?utm_source=chatgpt.com)
> For up-to-date features, security updates, and support, it's advisable to migrate to WiX v4.0 or the latest version, WiX v5.0.2, released on October 4, 2024.

## Migrating from WixSharp codebase targeting WiX3

The whole idea of WixSharp is to shield the developers from the details of WiX when it's possible/appropriate. Thus in most cases, you will only need to update the WixSharp NuGet packages and that's it.  

Of course, the breaking changes will need special attention. IE starting from WiX4 support for `Driver` has been dropped so you will need to make your decision about that.

WixSharp has already done work for remapping WixSharp API to the new WiX4 schema so you do not need to actively redesign your code. WiX team also did an excellent job of providing fixing suggestions on the compile failures caused by the compatibility issues. Thus if you stumble on the case when WixSharp does not cover new schema and does not offer any workaround, please log this issue and it will be addressed promptly.

Custom UI support is practically the same. No changes for the developers. All things are remapped to WiX4. Unless you are just using very old templates. Thus the review of the custom UI is highly recommended. You can just create a WiX4 custom UI project in VS and compare the dialog's new 
initialization routine to the one that you were using in your codebase now.

---

While WixSharp successfully migrated to WiX4 and later to WiX5, the below sections on this page are still useful for highlighting the differences between WiX editions. So you can treat it as legacy documentation.

---

## Why WiX4?

With the release of WiX v4 on April 5 2023, the need for its integration with WixSharp became a logical step in the evolution of WixSharp as a product.

Though, it must be said that there is no strong technical reason for WixSharp to do anything about WiX v4. Why that?

WiX was the answer to the absurd situation when MSI toolchain was virtually absent and required manual editing of setup database tables (msi file). WiX has solved this problem brilliantly by providing compilers for the setup database specification expressed as XML syntax. <br>_For those who are not aware, every msi file is a database with multiple tables (e.g. Properties, Binary, Directory, Component, Dialog) that is used by MSI runtime to execute a deployment workflow on the target system._

WixSharp is the answer to the situation when you need to think about your setup not in the deployment scenario categories but in setup database tables. WixSharp lets developers define deployment as "I want to deploy these files to this location" and "I want to execute this behaviour at this stage of installation". All this with a single tool (VS/MSBuild) and with a single setup file with the first-class programming language C#. And a cherry on top is the ability to build setup custom UI with a proper UI framework (standard WinForms or WPF) as opposed to MSI/WiX clumsy exotic XML-based markup with zero tooling support (e.g. UI Designer).   

Thus WixSharp already allows all this with WiX v3 so why go with WiX v4?

Well, there are a few good reasons. 

- Some of the nasty WiX defects are finally solved in WiX v4. 
- WiX v4 has an excellent new tool deployment model. All compilers and extensions are pulled in your CI as .NET tools and NuGet packages.
- MSI/WiX knowledge base will slowly evolve to mainly focus on WiX v4 so when developers are dealing with WiX syntax emitted by WixSharp at compile time.

As far as the overall migration plan goes, WixSharp will be following the ".NET Framework"-to-".NET Core" migration model.

Thus after the first full release of WixSharp on WiX v4, it will be available under the name `WiXSharp-WiX4`. And it will be supported for quite some time in parallel with `WixSharp` (targeting WiX v3).

After reaching maturity `WiXSharp-WiX4` will be distributed under the name of `WiXSharp`, while WiX v3 edition will become `WiXSharp-WiX3`.

And at some point `WiXSharp-WiX3` will become obsolete and retired in its own GitHub repository:

![image](https://github.com/oleg-shilo/wixsharp/assets/16729806/2ed4ce17-2515-4a66-893c-c535abe311bb)

Some interesting discussions and notes:
- https://github.com/wixtoolset/issues/issues/7670
- https://github.com/orgs/wixtoolset/discussions/7591
- https://github.com/wixtoolset/issues/issues/7625
- https://github.com/oleg-shilo/wixsharp/issues/1282
- https://github.com/oleg-shilo/wixsharp/issues/1281

## Migrating WixSharp solution from targeting WiX3 to WiX4+

The migration path can be accomplished by following one of these approaches:

1. Using that latest WixSharp nuget package. 
   This brings the required compilers and the integration with the WiX toolset installed. This step is nothing else but a trivial change of the nuget package  `WixSharp` -> `WixSharp_wix4`. You may need to address some compile errors if the API you were using before is no longer available.  

2. You can update your project structure to the new WiX4+ compatible schema either by creating the new project from SV WixSharp project templates and bringing your business logic into it.
  Alternatively, you can update the project file manually to import the correct nuget packages and have the required post-build steps.
  To see what exactly the exact changes between WiX3 and WiX4+ templates, you can analyse [WixSharp (WiX3-4).zip](bin/WixSharp%20%28WiX3-4%29.zip) file. It contains two sample templates that were created for the most comprehensive scenario - "Custom UI". 
  The KDif3 screenshot below shows only a few different files. Though only one (*.csproj) has some meaningful changes. The rest is just random GUID difs and the "using ..." order.

![image](https://github.com/user-attachments/assets/3c6cd42d-71db-4133-8a9e-b0dd589c5a18)