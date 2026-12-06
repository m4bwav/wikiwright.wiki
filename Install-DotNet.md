You need the **.NET 10 SDK** only when the wiki is for a NuGet package: its verification program is a .NET 10 file-based app (`dotnet run`). The helper itself does not need it.

## Do you already have it?

Open a terminal (Windows: press Start, type `PowerShell`, press Enter. macOS: press Cmd+Space, type `Terminal`, press Enter. Linux: Ctrl+Alt+T) and run:

```sh
dotnet --version
```

If it prints a version number, skip to [Getting started](Getting-Started). If it prints `'dotnet' is not recognized` or `command not found`, install it below.

## Windows

1. Go to Microsoft's page, <https://dotnet.microsoft.com/download>, and click the newest **.NET SDK** for Windows x64.
2. Run the installer, then open a new terminal.

Or with winget:

```sh
winget install --id Microsoft.DotNet.SDK.10 --exact
```

## macOS

Not tested on macOS; written from <https://learn.microsoft.com/dotnet/core/install/macos>, read 2026-12-06. Download the macOS installer from the same download page and open it.

## Linux

Not tested on Linux; written from <https://learn.microsoft.com/dotnet/core/install/linux>, read 2026-12-06. That page lists the package for each distribution; on Ubuntu, `sudo apt install dotnet-sdk-10.0`.

## Check the install

```sh
dotnet --version
```

```text
10.0.401
```

That is from Windows 11 on 2026-12-06. File-based apps need .NET 10 or later; packages that target older frameworks, .NET Framework 4.8 included, still run through it.

## If something goes wrong

- `dotnet run` says the SDK is too old for a file-based app: install the .NET 10 SDK or later.
- `'dotnet' is not recognized` right after installing: open a new terminal, or restart the agent.
- More in [Troubleshooting](Troubleshooting).
