Here is some information that might be useful for power users who want to understand WinPX inner workings.

## WinPX application type

WinPX is a native Win32 Windows application that is built using C/C++ and the Microsoft Visual Studio toolchain.

## WinPX package format

WinPX is a hybrid Win32 application that can run both as an **unpackaged** application and as a **packaged** application.

### Unpackaged application

When you download and run WinPX as a **stand-alone executable**, WinPX runs as an **unpackaged** application.

An unpackaged application is a traditional Win32 application that will:

- Run with the same privileges as the user who started it
- No filesystem or registry virtualization

For instance:

- Executable is typically installed to `C:\Program Files\...`.
- Settings will be stored under the registry key `HKEY_CURRENT_USER\Software\Marius Greuel\WinPX`.

### Packaged application

When you install WinPX from the **Microsoft Store** or an **MSIX package**, WinPX runs as a **packaged** application.

A packaged application is a modern **Windows app** that will:

- Be more secure, as it runs in a sandboxed environment.
- Users can cleanly uninstall or reset the application.
- Users can control the startup behavior via the Windows **Settings** app.

For instance:

- Executable is typically installed to `C:\Program Files\WindowsApps\...`.
- Settings will be stored at `C:\Users\eur2fe\AppData\Local\Packages\...`.
