# Skribbl

Skribbl is a multiplayer drawing and guessing game for Windows. One player draws a secret word while the others type guesses in chat. The included word list is in Romanian.

[Watch the project demo on Google Drive](https://drive.google.com/file/d/12xymZgyJs11AEa2ckRiU7voXYyB4keOr/view?usp=drive_link)

**2–4 players · 4 rounds · 60 seconds per turn**

Each player draws once per round. The drawing tools include a pen, eraser, fill bucket, shapes, color picker, and undo/redo. Guesses must match the whole word, ignoring capitalization. When someone guesses correctly, chat announces their name without revealing the answer. Both drawing and guessing earn points, and the highest score wins.

## Build on Windows

The repository contains two Visual Studio solutions. Both build the shared `PasswordHashing` DLL. Use **Debug | x64** for both solutions.

1. Install Visual Studio with **Desktop development with C++**, the **MSVC v143** toolset for Visual Studio 2022, and a Windows SDK.
2. Install Qt **6.10.2 for MSVC 2022 64-bit** and **Qt Visual Studio Tools**. Register the kit as `6.10.2_msvc2022_64` in Qt Versions, or select your local kit in the Client project's Qt settings. The client uses Qt Core, GUI, and Widgets.
3. Make CPR, Crow, SQLite, and sqlite_orm available to MSBuild. If you use vcpkg in classic mode, run these commands with `vcpkg` on your PATH.

   ```powershell
   vcpkg install cpr:x64-windows crow:x64-windows sqlite3:x64-windows sqlite-orm:x64-windows
   vcpkg integrate install
   ```

4. Open [Server.sln](Server.sln) and choose **Build → Build Solution**. Repeat with [Client.sln](Client.sln).

## Play a local game

The [server](Server/routing.cpp) listens only on `127.0.0.1:18080`. Run one server and a separate client for each player **on the same computer**. Entering another computer's IP in the client won't work with the default server configuration.

1. In `Server.sln`, set **Server** as the startup project. Set **Project Properties → Debugging → Working Directory** to `$(ProjectDir)` and start the server.
2. Open [http://127.0.0.1:18080/](http://127.0.0.1:18080/) in a browser. You should see `Hello, Skribbl World!`. Leave the server running.
3. In `Client.sln`, set **Client** as the startup project. Press **Ctrl+F5** twice to launch two clients. In each window, enter just `127.0.0.1` and connect. The client adds the protocol and port.
4. Register or sign in with a different account in each window. Registration requires a password of at least six letters and digits, including an uppercase letter, a lowercase letter, and a digit. Symbols aren't accepted.
5. In the first window, select **Create Room**, choose the player limit, and select **Create Lobby**. Copy the **Room ID**.
6. In the second window, select **Join Room**, enter the ID, and select **Join**. The host can select **Start Game** once a second player joins.

## Database and custom words

The server looks for `skribbl.sqlite` and `words.txt` in its working directory. Running from [Server/](Server/) uses the checked-in database, so registering accounts and playing can change that file.

The server imports [words.txt](Server/words.txt) **only when the word table is empty**. To try a custom list without changing the bundled database, point the server's working directory at a new folder and put a `words.txt` file there. Use one word per line and include at least 16 distinct words for a full four-player game. On startup, the server creates a separate database in that folder.

## Code guide

| Component | Where to start |
| --- | --- |
| Desktop client | [DrawingWidget.cpp](Client/DrawingWidget.cpp) handles the canvas. [NetworkWorker.cpp](Client/NetworkWorker.cpp) polls the server for room updates through [RoutingManager.cpp](Client/RoutingManager.cpp). |
| HTTP server | [RouteManager.cpp](Server/RouteManager.cpp) registers Crow routes for accounts, rooms, chat, and gameplay. |
| Game rules | [Game.cpp](Server/Game.cpp) rotates the drawing player, checks guesses, and tracks scores. [Round.cpp](Server/Round.cpp) manages the current word, timer, and drawing. |
| Storage and accounts | [database.cpp](Server/database.cpp) manages SQLite data through sqlite_orm. [Hashing.cpp](PasswordHashing/Hashing.cpp) implements password hashing with the Windows CryptoAPI. |

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| MSBuild reports `MSB8020` | Check that Visual Studio can find the **v143** platform toolset for both solutions, including the DLL project. |
| MSBuild cannot find `Qt.props` | Check the Qt Visual Studio Tools installation and the `QtMsBuild` path. The repository doesn't bundle the Qt build files. |
| `Failed to initialize database` | Check that the working directory is writable and contains a populated database or a nonempty `words.txt`. |
| `Server is not running` | Check the browser test above, then confirm the client address is `127.0.0.1` without a port or URL prefix. |
