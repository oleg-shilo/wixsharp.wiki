## Overview

Signing all setup artifacts produced during WiX builds - such as MSI packages, bootstrapper EXEs, and cabinet files—is essential for ensuring authenticity, integrity, and trustworthiness of the installation process. 

A valid digital signature verifies that the setup files originated from a trusted publisher and have not been tampered with after being built. This protects end users from maliciously altered installers, prevents security warnings during installation, and ensures compliance with modern Windows security requirements such as SmartScreen and driver signing policies. In professional software distribution, signing is a critical final step that conveys both security and credibility.

Signing the setup artifacts is straightforward if authoring is a manual multistep process. It's enough just to insert extra steps for signing, and the problem is solved. However, if authoring is a part of the automated CI process (WiX, WixSharp, etc.) the things are a little more complicated.

WixSharp still allows for very manual end-to-end signing: 

| Scenario 1: CA and BA as separate assemblies           | Scenario 2: CA/ProjectEvents/BA in the build script             |
|---                                                     |---                                                              |
| 1. Build CA assembly (VS C# project)                   |1. Build CA _Build Script_ assembly (VS WixSharp MSI project)    |
| 2. Sign CA assembly                                    |2. Sign _Build Script_ assembly                                  |
| 3. Build MSI (VS WixSharp MSI project)                 |3. Build MSI (Execute _Build Script_)                            | 
| 4. Sign MSI file                                       |4. Sign MSI file                                                 |
| 5. Build custom BA assembly (VS C# project)            |5. Build BA _Build Script_ assembly (VS WixSharp Bundle project) |   
| 6. Sign custom BA assembly                             |6. Sign BA assembly                                              |   
| 7. Build WiX Bundle (VS WixSharp Bootstrapper project) |7. Build Bundle (Execute _Build Script_)                         |
| 8. Sign bundle exe file                                |8.  Sign bundle exe file                                         |

_Scenario 2_ can be implemented either by interrupting .NET build process or by calling `project.BuildCmd(...)` instead of `project.Build(...)`. This way the build script prepares all input artifacts but does not compile the into the final Mis/Bundle. Instead it creates a batch file for building the final Msi/Bundle. Thus you can execute its batrch file at any time. In this context, after signing at all input artifacts.

However, WixhSharp also allows automated signing of the intermediate artifacts so you can dramatically simplify the whole process:

| CA/ProjectEvents/BA in the build script                |
|---                                                     |
| 1. Build MSI&CA (VS WixSharp MSI project)              |
| 2. Build WiX Bundle (VS WixSharp Bootstrapper project) |

_Technically speaking both steps can be even done in a single VS project._

## Automated Signing 

Signing process is quite simple. Every WixShapp project type has an attribute `DigitalSignature`. If it is set then the one method `Apply` of this attribute object is invoked when then artifact is prepared for further processing and needs to be signed.
You can either use one of the predefined `DigitalSignature` types:

```c#
  project.SignAllFiles = true;
  project.DigitalSignature = new DigitalSignature
        {
            PfxFilePath = "TempTestCert.pfx",
            Password = "password123",
            Description = "MyProductMsi",
        };
. . .
  bundle.DigitalSignature = new DigitalSignatureBootstrapper
        {
            PfxFilePath = "TempTestCert.pfx",
            Password = "password123",
            Description = "MyProductBundleMsi",
        };
```

Or you can even fully the signing (custom `DigitalSignature` type) by yourself:

```c#
  project.SignAllFiles = true;
  project.DigitalSignature = new GenericSigner
        {
            Implementation = (file) =>
            {
                Console.WriteLine($"Signing {file} ...");
                // invoke your signing tools here
                return 0;
            }
        };

```

The complete end-to-end sample can be found [here](https://github.com/oleg-shilo/wixsharp/blob/master/Source/src/WixSharp.Samples/Wix%23%20Samples/SigningBundle/setup.cs)

**Note**

Since the files being signed (or processed by any other WiX authoring tools) can be locked by the build process the signing tools may fail since they require write access to the file being signed.

To overcome this problem WixSharp always check if the file is locked before applying the digital signature. And if I is then it creates a shadow cop[y that is signed and then used in the further aurutjhoring steps: 
 
<img width="1133" height="248" alt="image" src="https://github.com/user-attachments/assets/846d76cb-4906-46f4-a7c4-fcbe3d8b0610" />
