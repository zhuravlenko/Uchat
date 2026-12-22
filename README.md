Innovation Campus project

# Clover Chat

Clover Chat is a client-server messaging app built with C# and .NET 8. It includes a Windows desktop client and a TCP server with a SQLite-backed store.

## Screenshots

<p align="center">
  <img src="screenshots/login.png" alt="Clover Chat sign-in screen" width="32%">
  <img src="screenshots/global-chat.png" alt="Global chat with stickers" width="32%">
  <img src="screenshots/direct-chat.png" alt="Direct chat conversation" width="32%">
</p>

## Features

- Account registration and sign-in
- Global, direct, and group conversations
- Message history, editing, and deletion
- Image, GIF, sticker, and voice-message support
- User profiles and avatars
- Scheduled messages
- SQLite persistence on the server

## Project layout

- `uchat/` — Windows desktop client built with WinUI 3 and Windows App SDK
- `uchat_server/` — .NET 8 TCP server and SQLite database
- `screenshots/` — application screenshots
- `uchat.sln` — solution for building both projects

## Requirements

- .NET 8 SDK
- Windows and the Windows SDK to build and run the desktop client
- Windows App SDK runtime for the client

## Build

From the repository root, build both projects:

```powershell
dotnet build .\uchat.sln -c Release
```

## Run

Start the server in one terminal. It accepts a port from `1` to `65535`:

```powershell
dotnet run --project .\uchat_server\uchat_server.csproj -- 1337
```

Start the client in another terminal, passing the server IP address and port:

```powershell
dotnet run --project .\uchat\uchat.csproj -- 127.0.0.1 1337
```

For a server on another machine, replace `127.0.0.1` with that machine's IP address and make sure the selected port is reachable.

The server creates and initializes `uchat.db` next to its application files on first start.
