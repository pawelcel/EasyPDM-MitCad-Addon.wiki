# EasyPDM for MitCad

EasyPDM in [MitCad](https://github.com/mitcad/Mitcad): **Upload**, **Download** and **Report a
problem** for the design open in MitCad, from the menu of an icon in the system tray, to send it to an
[EasyPDM](https://github.com/pawelcel/EasyPDM) server and fetch designs from it.

![MitCad with an assembly downloaded from EasyPDM: the components in its tree carry their EasyPDM numbers and revisions](images/mitcad-window.png)

## How it works

MitCad has no plugins, so EasyPDM lives beside it: **EasyPDM for MitCad** is one small program with
an icon in the system tray. Its commands work on the design open in MitCad's window, which it reaches
through MitCad's own local channel (on this computer only); the rest it does with MitCad's
command-line program, without a window. Nothing has to be installed or set up in MitCad.

## Pages

1. [Installation](Installation): start the program, log in, start it with the computer
2. [Upload and Download](Upload-and-Download): the first upload, assemblies, new revisions, downloads
3. [Troubleshooting](Troubleshooting): what a message means

Needs MitCad 0.94 or later and an EasyPDM server from 26.12.1 (Report a problem: 26.12.18). How
EasyPDM itself works (projects, statuses, revisions, the BOM) is on the
[EasyPDM wiki](https://github.com/pawelcel/EasyPDM/wiki).
