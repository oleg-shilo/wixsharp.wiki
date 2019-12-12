The feature is already implemented but this page is still under construction.

==========================================

MSI does not support localization in a traditional (multi-language) way. Thus a given msi file contains all UI text content embedded in a single language in the `UIText` table. And if you want to build msi with non default language you will need indicate the desired language (and the localization file if you use any custom UI text):

```C#
project.Language = "de-de";
project.LocalizationFile = "WixUI_de-de.wxl";

project.BuildMsi();
```

And if you are customizing any UI dialogs you will need to have the new/changed UI text reflected in the localization file.

The things are more complicated when you need to have one msi that supports multiple languages. The problem is that MSI has only a single repository for UI text - `UIText` table. 

To overcome this problem you have to use a "trick". You can embed (in your MSI) multiple transformation routines that can update the `UIText` table content with a new language equivalent at runtime just before displaying the UI. And if this msi is executed on the OS, which language matches one of the embedded transformations, this transformation will be automatically triggered and effectively switch the setup UI language. Alternatively you can force the the transformation manually via command line parameters of `msiexec.exe` or your bootstrapper:

_1031 - German language id_
```ps
msiexec /i setup.msi TRANSFORMS=:1031
```

Generating transformations and embedding them is not a bit convoluted even though not terribly difficult:
1. Build primary msi with the default localization (e.g. `setup.en-US.msi`).
2. Build msi with the alternative localization (e.g. `setup.de-DE.msi`).
3. Use `torch.exe` analyze the difference between these two msi files and store it as a transformation file (e.g. `setup.de-DE.mst`).
4. Insert transformation file content with language ID as a key in the `_Storages` table of the primary msi file.
5. Update primary msi summary section with the list of all supported languages' IDs. 

Thanks WixSharp all this can be automated:

```c#
// #1
product.Language = "en-US"; 
string productMsi = project.BuildMsi(path);

// #2-3
product.Language = "de-DE"; 
string mstFile = project.BuildLanguageTransform(productMsi, "de-DE");

// #4
productMsi.EmbedTransform(mstFile);

// #5
productMsi.SetPackageLanguages("en-US,de-DE".ToLcidList());
``` 

If you need to use custom UI text then you may also need to supply custom localization file in `BuildLanguageTransform(...)`. 


And if you don't need any customization then you can simply use a single method `BuildMultilanguageMsi` that encapsualtes the all code above: 

```C#
var product =
    new ManagedProject("My Product",
        new Dir(@"%ProgramFiles%\My Company\My Product",
            new File("readme.txt")));

product.Language = "en-US,de-DE,ru-RU";
product.GUID = new Guid("6f330b47-2577-43ad-9095-1861bb258777");

product.OutFileName = $"{product.Name}.ml.v{product.Version}";
product.BuildMultilanguageMsi();
```