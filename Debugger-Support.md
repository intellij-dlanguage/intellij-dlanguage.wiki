On MacOS and Linux debugging is possible using GDB. Enter in Settings -> Languages & Frameworks -> D Tools -> GDB the path to the gdb executable.

On Windows debugging of executables is possible using Mago-Mi. The latest version of Mago-Mi you can find on [AppVeyor](https://ci.appveyor.com/project/rainers/mago/build/artifacts).

To debug x86_64 applications you need also MagoRemote.exe and a regedit key `HKEY_LOCAL_MACHINE\SOFTWARE\WOW6432Node\MagoDebugger`. The value should be `Remote_x64` containing path to _MagoRemote.exe_ (e.g. "C:\Program Files (x86)\VisualD\Mago\MagoRemote.exe").

In addition, it is also possible to use WSL (Windows Subsystem for Linux) to compile from Windows Linux binaries and debug them using GDB which also runs on WSL. Due to a bug in WSL you need Windows 10 1803 or later. Create a file called _dubwsl.bat_ with content:

```bash
@ECHO OFF
wsl dub
```

and a file _gdbwsl.bat_ with content:

```bash
@ECHO OFF
wsl gdb
```

Set as dub path the filepath to dubwsl.bat and as gdb path the path to gdbwsl.bat. You will also need DMD and GDB installed on your WSL Linux file system.