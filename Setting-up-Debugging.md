## Setting up Build & Run

1. Install the [DreamMaker Language Client][dmlc] extension for [Visual Studio Code][vsc].
2. Press Ctrl+Shift+D to access the Debug view.
3. Click the "create a launch.json file" link to create a launch configuration.
   1. On older versions, click the gear icon ![create-launch-json][gear].
4. From now on, pressing F5 will build and run the project.

[dmlc]: https://marketplace.visualstudio.com/items?itemName=platymuus.dm-langclient
[vsc]: https://code.visualstudio.com/
[gear]: https://user-images.githubusercontent.com/222630/70868734-6583fd80-1f38-11ea-8587-f7ec3974d334.png

## Setting up debugging

Add this proc to your codebase and call it at the top of `/world/New()`:

```dm
/world/proc/enable_debugger()
    var/dll = world.GetConfig("env", "EXTOOLS_DLL")
    if (dll)
        call(dll, "debug_initialize")()
```

The debugging hooks will automatically activate when the project is run with F5. Use Ctrl+F5 to run without debugging. The debugging hooks will not activate when not configured, so this code can be safely committed to source control.

[extools.dll]: https://github.com/MCHSL/extools/releases

## Using the debugger

For a general overview, read [Debugging in Visual Studio Code][vscode-debug].

[vscode-debug]: https://code.visualstudio.com/docs/editor/debugging

# Advanced configuration

### Run without building
Edit `launch.json` and remove or comment out the `"preLaunchTask"` line.

### Debugging on Linux
DreamSeeker and the debug hooks will work under Wine with no additional configuration. Use an attach configuration if running DreamDaemon under Wine. Debugging the Linux-native DreamDaemon is not currently supported.

### Attach configurations

Mode and port parameters can be passed to `debug_initialize`. The default is as if you had written:
```dm
var/mode = world.GetConfig("env", "EXTOOLS_MODE") || "NONE"
var/port = world.GetConfig("env", "EXTOOLS_PORT") || "2448"
call(dll, "debug_initialize")(mode, port)
```

Set `EXTOOLS_MODE` when running DreamSeeker or DreamDaemon or adjust `enable_debuger` to pass one of the following modes:

* BACKGROUND: listen for connections on the given port in the background.
* BLOCK: wait for a connection on the given port before resuming.

Edit `launch.json`, click "Add Configuration", and choose "BYOND: Attach to debugger". Ensure the
port numbers match.

Read more about [world.GetConfig](http://www.byond.com/docs/ref/info.html#/world/proc/GetConfig).

### Bundled Extools

To ensure compatibility, debug adapter releases bundle a copy of the `extools.dll` debugging hooks which they know how to communicate with and set `EXTOOLS_DLL` accordingly. If you don't want to use the bundled DLL, replace the relevant logic:

```dm
/world/proc/enable_debugger()
    if (fexists("./extools.dll"))
        call("./extools.dll", "debug_initialize")()
```

The debug adapter also sets `EXTOOLS_MODE` and `EXTOOLS_PORT` to appropriate values automatically.