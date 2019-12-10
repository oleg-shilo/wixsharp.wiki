The feature is already implemented but this page is yet to be written.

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