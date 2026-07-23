# TinyChat Serverless LAN Messenger

TinyChat is a Windows-only, serverless LAN messenger built with .NET 5 and WPF.

Current version: **0.5.5**

Highlights:
- automatic LAN discovery
- direct peer-to-peer chat
- local SQLite history
- shared folders and resumable transfers
- group chat and offline replication foundations
- diagnostics and logging
- automatic Windows Firewall configuration

## Administrator / firewall behavior
TinyChat requests administrator elevation at startup and automatically creates the required inbound Windows Firewall rules for UDP 47200, TCP 47210, and TCP 47211. Windows may display its standard UAC consent prompt; a normal desktop app cannot legitimately bypass UAC.

## Build
```powershell
dotnet restore
dotnet build
```

For a self-contained release:
```powershell
.\build-release.ps1
```
