# Run Devious with Jagex account on Linux

1. Install [Bolt](https://github.com/Adamcake/Bolt)

1. Launch Bolt and login to your account

1. Click the Settings cog wheel next to your account name

1. Click `Configure RuneLite`

1. In the text box next to `Client arguments` enter the following:

    ```
    --insecure-write-credentials
    ```

1. Click `Save`, exit the menus and click `Play`.

1. Close the game

1. If you haven't run Devious at least once:

    ```bash
    mkdir ~/.openosrs
    ```

1. Copy the credentials file

    Note: Your locations may be different. If you're having trouble finding the correct runelite directory just start the client using Bolt and execute `ps -ef | grep runelite`. The path will be in the arguments of the command of the process.

    ```bash
    cp ~/.local/share/bolt-launcher/.runelite/credentials.properties ~/.openosrs
    ```

1. Start Devious, enjoy

# Run Devious with Jagex account on Windows

1. Follow https://github.com/runelite/runelite/wiki/Using-Jagex-Accounts

1. If you haven't run Devious at least once (Powershell):

    ```powershell
    mkdir ~/.openosrs
    ```

1. Copy the credentials file (Powershell)

    ```powershell
    cp ~/.runelite/credentials.properties ~/.openosrs
    ```

2. Start Devious, enjoy