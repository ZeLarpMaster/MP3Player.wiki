## Requirements
This software requires [EiffelStudio](https://www.eiffel.com/eiffelstudio/) and the [Game2 library](https://github.com/tioui/Eiffel_Game2).

### Eiffel Game2
1. **Download** the file [Eiffel_Game2.zip](https://github.com/tioui/Eiffel_Game2/raw/windows_build/Eiffel_Game2.zip)
2. **Unzip** the file Eiffel_Game2.zip
3. **Move** the directory "game2" in the "contrib/library" folder of EiffelStudio. Normally, this folder is in "C:\Program Files\Eiffel Software\EiffelStudio xx.yy GPL\".
4. If using a **32 bits compiler**, put all ".dll" files of the `C_lib_win\DLL32` directory in the new project directory or in the `C:\Windows\System32\` (or in SysWOW64 if you use a 64bits Windows).
5. If using a **64 bits compiler**, put all ".dll" files of the `C_lib_win\DLL64` directory in the new project directory or in the `C:\Windows\System32\` (On a Windows 64 bits system of course).

### Git Bash
Git is needed to download the MP3Player from GitHub.

* Download Git for Windows here: <https://git-for-windows.github.io/>

**Run the setup program** by double-clicking it. You'll go through a series of prompts. **Make sure you check the boxes**:

- [X] `Use Git from Git Bash only` (under **Adjusting your PATH environment**)
- [X] `Checkout Windows-style, commit Unix-style endings` (under **Configure the line ending conversions**)
- [X] `Use MinTTY (the default terminal MSYS2)` (under **Configuring the terminal emulator to use with Git Bash**)

At the end of the installation, you will **be able to use Git Bash** by **right-clicking a folder** and selecting `Git Bash` (or `Git Bash Here`) from the menu.

### Cloning
Open **Git Bash** in the folder of your choice (as explained at the end of the last section) and enter the following command to **clone** (download) the MP3Player.

    git clone https://github.com/XDki113r/MP3Player.git

After using this command, a folder called `MP3Player` will be added in the folder where you opened **Git Bash**

### Compiling and running
Open the `mp3_player.ecf` with **EiffelStudio**, compile the **finalized** version of the program (`Compile` --> `Finalize`), discard assertions if asked, and run the finalized version (`Run` --> `Finalized`).