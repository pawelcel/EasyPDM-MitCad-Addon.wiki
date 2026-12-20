# Troubleshooting

Every outcome shows as a desktop notification, and the menu's **Show the log** opens the program's log:
`~/.local/state/EasyPDM/mitcad.log` on Linux, `%LOCALAPPDATA%\EasyPDM\mitcad.log` on Windows.

| What you see | Why, and what to do |
|---|---|
| No EasyPDM icon in the system tray | The program is not running: start `easypdm-mitcad` ([Installation](Installation), step 2). |
| *MitCad was not found on this computer* | Start MitCad, or choose its program with **MitCad program…** in the menu. |
| *MitCad is not running* / *No design is open in MitCad* | Upload and Report a problem work on the design open in MitCad's window: open it there first. |
| *The design has not been saved yet* | Save it in MitCad once, then Upload. |
| *Not logged in to EasyPDM, or the login has expired* | **Log in…** again ([Installation](Installation), step 3). |
| *The sign-in was not approved in time* | Allow it in the browser within ten minutes, or start **Log in…** again. |
| *Cannot reach the EasyPDM server* | The server is off or the address is wrong; **Log out** and **Log in…** with the right address. |
| The upload is refused for its file type | The server's list of allowed file types lacks `.mitcad` ([Installation](Installation), On the server). |
| *… is released* | Uploading starts a new revision: say what changes when asked. |
| *… is in review and cannot take a new file now* | Wait until the review is decided, or take it back to work in EasyPDM. |
| *This design's item is not on …* | The design was uploaded to another EasyPDM server, or its item was deleted there. |
| *Linked designs not found, left out* | The assembly links files that are not where it says; open it in MitCad and fix the links. |
| *The download folder … no longer exists* | The folder was removed or its drive is not there: choose another with **Folder…**. |
| *Nobody chose the item in the browser within 10 minutes* | The request waited in the browser too long: start the command again. |
| A MitCad window waits for an answer | MitCad refuses commands while one of its dialogs is open: answer it, then try again. |
| *Cancelled in the browser* | The transfer panel's **Cancel** was clicked; what was already sent stays in EasyPDM. |
