# WiX6 Licencing

Starting from [WiX Toolset v6 is distributed](https://github.com/wixtoolset#open-source-maintenance-fee) under a new licencing model [Open Source Maintenance Fee](https://opensourcemaintenancefee.org/)

## WiX6 Licencing - impact on WixSharp

No impact.
- WixSharp is not built with WiX Toolset
- WixSharp is not distributed with WiX Toolset
- WixSharp does not distribute WiX Toolset

**_WixSharp is available under a pure Open Source Licence [MIT](https://licenses.nuget.org/MIT). This covers both use of the product and support._** 

WiX is only a dependency of WixSharp, the same way as any other dependency package/tool.

The relationship between WiX and WixSharp is somewhat similar to the relationship between Python and PyCharm (or Qt and VSCode). The two products are completely individual products, managed independently and distributed under individual licenses. Even though both products are involved in the delivering intended development experience to the user.  

Note, the WixSharp legacy package '[WixSharp.wix.bin](https://www.nuget.org/packages/WixSharp.wix.bin)' that does include WiX binaries is discontinued. Currently, it is only available for demo/debugging purposes and is not used by any current WixSharp nuget packages. These legacy WiX binaries are the older ones (v3) that were distributed under [MS-RL license](https://licenses.nuget.org/MS-RL). licence.

## WiX6 Licencing - impact on developers

As stated before, WixSharp does not distribute WiX toolset but only assists the user with using these tools. This means that the developers will need to decide which version of WiX to use based on the licensing implications.

WixSharp is fully transparent for WiX version. Thus, a simple command `dotnet tool update --global wix` brings the latest WiX tools, and WixSharp will be executing them at compile time.

This also means that you can choose to install an older toolset that is covered by a more appropriate (for you) license:

```
dotnet tool install --global wix --version 5.0.2
```

---

### Opinion

_(Not legally qualified)_

I read the explanation from the [WiX Licence](https://github.com/wixtoolset/#open-source-maintenance-fee) page. My impression is that they are not trying to restrict the use of their product but rather to recover the cost of the support they provide. Thus, I would expect that you can use WiX as before, but if you need any support, then you need to pay an [Open Source Maintenance Fee](https://opensourcemaintenancefee.org/). My advice - you need to discuss the matter with WiX team.

Thus, ChatGPT explanation of 'Open Source Maintenance Fee' is consistent with that interpretation. At least as of 12 Apr 2024:

. . . . .

#### ✅ Yes – You Can Use the Tool for Free

Under this model:

- **You can use the open source software without paying any fee**, as long as you:
  - **Don’t request official support**
  - **Don’t require additional maintenance, updates, or SLAs from the vendor**

#### 🔒 When You Would Need to Pay

You may need to pay a maintenance/support fee if you:

- Want **official support** (e.g., guaranteed response time, bug fixes)
- Need **access to newer builds** or **enterprise features**
- Are using the tool in a **commercial setting** where vendor liability is required
- Want **training, consulting,** or **priority bug resolution**

#### ✅ TL;DR:

Yes, under the Open Source Maintenance Fee model, you can use the open source tool for free, without support, and without paying unless your use case triggers the conditions where a support contract is needed.