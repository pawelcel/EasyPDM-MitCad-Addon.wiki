# Installation

### 1. Get the program

Download `EasyPDM_MitCad_win-x64_vX.zip` (Windows) or `EasyPDM_MitCad_linux-x64_vX.zip` (Linux) from the
[latest release](https://github.com/pawelcel/EasyPDM-MitCad-Addon/releases/latest) and unpack it into
a folder it can stay in — starting with the computer (step 4) remembers the program's place. It is
one file, with nothing to install and no .NET needed.

### 2. Start it

Double-click `easypdm-mitcad` (`easypdm-mitcad.exe` on Windows). Its icon appears in the system tray,
and everything is in the icon's menu (right-click it on Windows).

![The EasyPDM for MitCad menu in the system tray: Upload, Download, Report a problem, Folder, Log out, MitCad program, Start with the computer, Show the log, Quit](images/tray-menu.png)

It finds MitCad by itself: the MitCad that is running, else where it was found before, else the usual
places (a MitCad AppImage in `~/Applications`, `~/.local/opt/mitcad`, `~/.local/bin`, `/opt` or
Downloads on Linux, `Program Files\Mitcad` on Windows, `mitcad-cli` on the PATH). If it does not, **MitCad program…** in the menu points it at MitCad.

### 3. Log in

**Log in…** asks for your EasyPDM server's address:

![The Log in window: the address of the EasyPDM server](images/login-window.png)

EasyPDM opens in the browser and asks to allow the program; click **Allow** when it shows the same code
as the program's notification:

![EasyPDM asks whether "EasyPDM for MitCad" may sign in as you, with the code](images/device-login.png)

The program gets a token of its own, listed under Settings → Users in EasyPDM, where it can be
revoked. Your password never passes through it. The token is kept in `~/.config/EasyPDM/mitcad.json`
(`%APPDATA%\EasyPDM` on Windows), readable only by you.

### 4. Start it with the computer

Tick **Start with the computer** in the menu: from your next login the icon is there by itself.

### On the server

If your EasyPDM server has a list of allowed file types (Settings → File storage), add `.mitcad` to
it.

Next: [Upload and Download](Upload-and-Download).
