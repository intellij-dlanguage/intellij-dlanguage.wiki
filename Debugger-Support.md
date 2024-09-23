On Linux (and possibly MacOS) debugging is possible using GDB. Windows users can use [Mago-Mi](https://github.com/rainers/mago) or WSL (Windows Subsystem for Linux).

![image](https://github.com/intellij-dlanguage/intellij-dlanguage/assets/870567/78475665-6bea-4507-a4fd-6dff609373cb)

Before attempting to debug your project binary make sure you have configured your D compiler (currently _dmd_ only) and _dub_ correctly. You need to make sure that Intellij has detected your compiler sources as well as and dependency sources. If you are using dub dependencies should be automatically scanned but you can also use the **Process D Libs** option from the tools menu.

You will also need to have added the path to your gdb installation. This can be done in:

_Settings_ -> _Languages & Frameworks_ -> _D Tools_ -> _GDB_

### Using a run configuration
![intellij-dlang-debugger](https://github.com/user-attachments/assets/6937e883-7867-4758-b3f6-ad78fe5a334c)

## Debugging on Windows

### Using Mago
 
Windows users familiar with [Mago-Mi](https://github.com/rainers/mago) should be able to get things running with the following. Note that this isn't officially supported functionality. If any of the following isn't working then please consider contributing any required changes with a detailed explanation of what isn't working and why, along with details of what the changes should be doing.

You will need a recent version of Mago-Mi. This can be found on [AppVeyor](https://ci.appveyor.com/project/rainers/mago/build/artifacts).

To debug x86_64 applications you need also MagoRemote.exe and a regedit key `HKEY_LOCAL_MACHINE\SOFTWARE\WOW6432Node\MagoDebugger`. The value should be `Remote_x64` containing path to _MagoRemote.exe_ (e.g. "C:\Program Files (x86)\VisualD\Mago\MagoRemote.exe").

### Using GDB via WSL

It is also possible to use GDB via WSL (Windows Subsystem for Linux). You'll need to compile using WSL as well and then use GDB to debug the binary. Please note that you will need Windows 10 1803 or later. Create a file called `dubwsl.bat` with the following content:

```bash
@ECHO OFF
wsl dub
```

and a file `gdbwsl.bat` containing:

```bash
@ECHO OFF
wsl gdb
```

Set as dub path the filepath to dubwsl.bat and as gdb path the path to gdbwsl.bat. You will also need DMD and GDB installed on your WSL Linux file system.