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
### Performance tips

Dedicated wiki page: https://github.com/oleg-shilo/wixsharp/issues/1173

### Debugging

Thanks to the fact that ManagedAction is implemented in a plain .NET assembly it can be debugged as easily as any other managed code. The most practical way of debugging is to put an assert statement and attach the debugger when prompted:

[CustomAction]
public static ActionResult MyAction(Session session)
{
    Debug.Assert(false);
    ...

Note, when attaching the debugger you need to ensure that you have your Visual Studio is running elevated. Otherwise your VS debugger you may not be able to attach.
When attaching, you will need to attach to the msiexec.exe process. Normally you will have two process: one is the system Windows Installer service and another one is the active MSI session.

![image](https://github.com/oleg-shilo/wixsharp/assets/16729806/b031d822-d502-4ea0-a7f1-e77c33e9f5d5)


### Checking prerequisite conditions as soon as possible.

Some of the checking can be done by native MSI mechanisms (e.g. `LaunchCondition`). Though you do not have much control over when the condition evaluated if you want it to be done before the UI is displayed. You also have rather limited control over CPU architecture context. Thus implementing the condition checking with C# seems like a more versatile option.

It is also important to recognize that you will need to handle both types of installation: with and without UI.
It seems to me that your task can be solved in a much easier way than it seems.

For "With UI" scenario place your C# routine in your earliest event that is `UIInitialized` event.
For "Without UI" scenario place your C# reading routine in your earliest event that is `Loaded` event.

If the target system does not meet the prerequisite conditions one of these events will detect it and prevents further installation.
If the target system does meet the prerequisite conditions then both events will do the check and happily pass the execution flow further to the chain.

You can read more about event driven WixSharp session architecture [here](This is the link to the wiki page that helps understanding how it works: https://github.com/oleg-shilo/wixsharp/wiki/Managed-Setup-Model#event-driven-custom-actions). And this is the diagram that can help you to understand the order of the events:

![image](https://github.com/oleg-shilo/wixsharp/assets/16729806/efbb4bbc-eacb-4de9-8f3f-d9b81677fbf1)