### How to make the Winform Dialogs look "Nice" (Not Fuzzy) for high res scaled monitors

``` c#
    public class ManagedBa : BootstrapperApplication
    {
        [System.Runtime.InteropServices.DllImport("user32.dll")]
        private static extern bool SetProcessDPIAware();

        protected override void OnStartup(StartupEventArgs args)
        {
            SetProcessDPIAware();   // https://stackoverflow.com/a/44839778
            Debug.Assert(false);
            base.OnStartup(args);
        }
```
---

### Performance tips
Dedicated wiki page: https://github.com/oleg-shilo/wixsharp/issues/1173

---

### Debugging

Thanks to the fact that ManagedAction is implemented in a plain .NET assembly it can be debugged as easily as any other managed code. The most practical way of debugging is to put an assert statement and attach the debugger when prompted:

[CustomAction]
public static ActionResult MyAction(Session session)
{
    Debug.Assert(false);
    ...

Note, when attaching the debugger you need to ensure that you have your Visual Studio is running elevated. Otherwise, your VS debugger you may not be able to attach.
When attaching, you will need to attach to the msiexec.exe process if you are debugging Managed UI and to rundll32.exe process if you are debugging a custom action.

Note: Normally you will have two msiexec.exe processes: one is the system Windows Installer service and another one is the active MSI session.

![image](https://github.com/oleg-shilo/wixsharp/assets/16729806/b031d822-d502-4ea0-a7f1-e77c33e9f5d5)

---

### Checking prerequisite conditions as soon as possible.

Some of the checking can be done by native MSI mechanisms (e.g. `LaunchCondition`). However, you do not have much control over when the condition is evaluated if you want it to be done before the UI is displayed. You also have rather limited control over CPU architecture context. Thus implementing the condition checking with C# seems like a more versatile option.

It is also important to recognize that you will need to handle both types of installation: with and without UI.
It seems to me that your task can be solved in a much easier way than it seems.

For "With UI" scenario place your C# routine in your earliest event which is `UIInitialized` event.
For "Without UI" scenario place your C# reading routine in your earliest event that is `Loaded` event.

If the target system does not meet the prerequisite conditions one of these events will detect it and prevent further installation.
If the target system does meet the prerequisite conditions then both events will do the check and happily pass the execution flow further to the chain.

You can read more about event-driven WixSharp session architecture [here](https://github.com/oleg-shilo/wixsharp/wiki/Managed-Setup-Model#event-driven-custom-actions). And this is the diagram that can help you to understand the order of the events:

![image](https://github.com/oleg-shilo/wixsharp/assets/16729806/efbb4bbc-eacb-4de9-8f3f-d9b81677fbf1)

Note, if you are using MSI native UI (or a third-party EmbeddedUI) you will not have WixSharp UI events `UIInitialized` and `UILoaded` fired.
In this case the only way to implement a universal generic checking is to use a bootstrapper with a single item (your msi) and the custom BA where you do your checking. 

While it's possible (e.g. MultiLanguageSupport sample) it seems like a very over-engineered solution for such a simple task. Thus you may want to consider a very simple functional equivalent but without a hefty price tag - [Self-executable_Msi](https://github.com/oleg-shilo/wixsharp/blob/6a60ce1f777c900b757da44b5926e0338d3a26eb/Source/src/WixSharp.Samples/Wix%23%20Samples/Managed%20Setup/Self-executable_Msi/setup.cs). It does the same thing but for fraction of the cost. 

---
### Cannot change Dialog size for CustomDialog.

The setup dialogs are just child elements (pages) of the shell window (top-level dialog). These pages are dynamically replaced when setup progresses to the next step in the sequence.

Thus, if you want to change the size of the visible dialog you need to simply traverse top to all parents until you reach the dialog without a parent (shell window) and then change its size.

Or you can just call:
```c#
project.UILoaded += e => e.ManagedUI.SetSize(800, 800);
```

---
### Showing MSI internal UI from bootstrapper application

_More info on custom BA can be found [here](https://github.com/oleg-shilo/wixsharp/wiki/Wix%23-Bootstrapper-integration-notes)_

If you are using stock BA application(s) then displaying MSI UI is done by setting the MSI package `DisplayInternalUI` and using an appropriate BA application:

_Show both standard BA and MSI UI:_

```c#
new Bundle("MyProduct",
    . . .
    new MsiPackage(productMsi) { DisplayInternalUI = true });

bundle.Application = new LicenseBootstrapperApplication(. . .);
``` 

_Show MSI UI but hide standard BA UI:_

```c#
new Bundle("MyProduct",
    . . .
    new MsiPackage(productMsi) { . . .});

bundle.Application = new WixInternalUIBootstrapperApplication { . . . };
``` 
_Show custom BA UI and MSI UI:_

```c#
new Bundle("MyProduct",
    . . .
    new MsiPackage(productMsi) 
    { 
        Id = "MyProductPackageId"
    });

bootstrapper.Application = new ManagedBootstrapperApplication("%this%") { . . . };

. . . 
public class ManagedBA : mba.BootstrapperApplication
{
    public ManagedBA(mba.IEngine engine, mba.IBootstrapperCommand command) : base(engine)
    {
        this.PlanMsiPackage += (s, e) =>
        {
            if (e.PackageId == "MyProductPackageId")
                e.UiLevel = e.Action == ActionState.Uninstall ?
                                INSTALLUILEVEL.ProgressOnly :
                                INSTALLUILEVEL.Full;
        };

        this.Command = command;
    }
``` 
See an interesting relevant discussion here: https://github.com/oleg-shilo/wixsharp/issues/1554

---

###  Azure pipeline build 

Based on [#1526](https://github.com/oleg-shilo/wixsharp/issues/1526):

```yaml 
task: DotNetCoreCLI@2
displayName: 'Install wix as a dotnet tool -- dotnet tool install --global wix'
inputs:
command: custom
custom: tool
arguments: 'install --global wix'
```

---

### How to skip a dialog based on a runtime condition

If you are using managed UI then it's easy. You just need to remove the not needed dialog from the runtime dialog sequence.Just iterate through the all dialogs, find the one you want to skip and remove it.

If you want to do it before UI is displayed then you can do it from the UI Initialized event:

```c#
project.UIInitialized += e =>
{
    if (needToSkip)
        e.ManagedUI.Shell.Dialogs.RemoveAt(1); // remove Licence dialog
};
```

If you want to do it from a specific dialog then you do the same but from the dialog event handler. IE on next button click of a previous dialog
```C#
// WPF 
public void GoNext()
{
    if (needToSkip)
        this.shell.Dialogs.RemoveAt(1); // remove Licence dialog
}

// WinForm
void next_Click(object sender, EventArgs e)
{
    if (needToSkip)
        this.Shell.Dialogs.RemoveAt(1); // remove Licence dialog
}
```

---

### How to sign all WixSharp DLLs 

_See more details on the [dedicated Wiki page](https://github.com/oleg-shilo/wixsharp/wiki/Signing-Setup-Artifacts)_

All WixSharp SDK assemblies are already signed. However, any other files included in the msi package may not be as normally it is a developer's responsibility to sign them. This can be assisted with WixSharp though. Thus by setting `project.SignAllFiles` to true you can trigger signing the files included in the MSI just before assembling the msi file. And you can control some aspects of the signing process (e.g. which files to sign) via `Compiler.SignAllFilesOptions` settings. See [signing](https://github.com/oleg-shilo/wixsharp/blob/wix-v4-master/Source/src/WixSharp.Samples/Wix%23%20Samples/Signing/setup.cs) sample.

```c#
Compiler.SignAllFilesOptions.SkipSignedFiles = true;
...
project.DigitalSignature = new DigitalSignature
                {
                    PfxFilePath = "wixsharp.pfx",
                    Password = "my_password",
                    Description = "MyProduct",
                    TimeUrl = new Uri("http://timestamp.verisign.com/scripts/timstamp.dll")
                }
project.SignAllFiles = true;
```

---

### Signing files with Azure Trusted Signing

There is an excellent discussion with the solution on this topic: [discussion #1742](https://github.com/oleg-shilo/wixsharp/discussions/1742#discussioncomment-12138388)

---

### How to handle FormClosing Event in custom UI

If you are using Custom UI then your dialogs will be hosted in the top-level WinForm (shell) and all `Closing` events will be triggered there.
Thus you will need to subscribe for the top level form dialog events instead. 

This is how you can do it in WPF dialog:

```C#
public partial class WelcomeDialog : WpfDialog, IWpfDialog
{
    . . .

    public void Init()
    {
        var topWindow = this.ManagedFormHost.Parent as System.Windows.Forms.Form;
        topWindow.FormClosing += (sender, e) =>
        {
            MessageBox.Show("Closing...");
        };

        ViewModelBinder.Bind(new CustomDialogModel { Host = ManagedFormHost }, this, null);
    } 
```

For WinForms it is the same approach with a very slight difference.

```c#
public partial class UserNameDialog : ManagedForm, IManagedDialog
{
    public UserNameDialog()
    {
        InitializeComponent();
    }

    void UserNameDialog_Load(object sender, EventArgs e)
    {
        var topWindow = this.Parent as Form;
        topWindow.FormClosing += (s, _) =>
        {
            MessageBox.Show("Closing...");
        };
        . . .
```

---

### How to persist bundle variables

You should declare them as persisted. Then you can use them as even if your session was interrupted (e.g. for reboot).

```c#
bundle.Variables = new[]
{
    new Variable("LogFileLocation", @"C:\temp\setup.log") { Persisted = true  },
    . . .
```

Special thanks to @AwesomeM4rc for conducting the investigation and [capturing the result](https://github.com/oleg-shilo/wixsharp/discussions/1779#discussioncomment-12910908). 

---

### Dealing with "SFXCA: Failed to create temp directory. Error code 5 CustomAction WixSharp_InitRuntime_Action..."

This error is the result of the effective permissions set on a given environment. It is neither triggered by WixSharp nor WiX runtimes. This is one of the most useful user findings for this problem: [#1940](https://github.com/oleg-shilo/wixsharp/issues/1940). Particularly [this post](https://github.com/oleg-shilo/wixsharp/issues/1940#issuecomment-4989292244).

Updating to a later version of WiX toolset (v5 and higher) may help.

---

### Setting Product Icon

_Based on #1854_

There are three distinctive use cases for displaying the product (custom) icon:

1. Icon for the MSI file (not supported in WiX v5 and higher)
2. Icon to appear in the AddRemovePrograms (ARP) applet
3. Icon that appears in the Managed UI dialog. It is the very same icon that appears on the taskbar.

The easiest way to do this is to use the extension method `SetProductIcon`:
```c#
project.SetProductIcon(@"release\app_icon.ico");
```

---

### Semantic Versioning Support

You can partially use Semantic Versioning (SemVer) in an MSI built with WixSharp — but with important limitations due to the Windows Installer format.

** Why the Limitation?**

The **Windows Installer (MSI) format** only supports versions in this format:
`major.minor.build`

- Each part must be a **non-negative integer**
- Values must be in the range `0–65535`
- **No support for:**
        - Pre-release tags like `-beta, -rc.1`
        - Metadata like `+build.123`

So **you can't directly use full SemVer** (e.g., `1.2.3-beta+sha.d34db33f`) in the `Version` field of your .msi.

** What You Can Do**

**✔️ Use Numeric SemVer Core: `MAJOR.MINOR.PATCH`**

You can directly use numeric SemVer versions, like:
`project.Version = new Version("1.2.3");`

**✔️ Encode Pre-release/Build Info Elsewhere**

To include semver metadata like `-beta`, `+git.sha`, you can:

1. Append it to the MSI filename, e.g.,
    `MyApp-1.2.3-beta.msi`
2. Write it into Add/Remove Programs (ARP) using ARPCOMMENTS or ARPPRODUCTICON
3. Use a CustomAction to write full version info into:
    - Registry
    - A config file
    - A desktop shortcut name
    - etc.
