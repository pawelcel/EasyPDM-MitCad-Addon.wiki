# Upload and Download

## First upload

Open a design in MitCad, save it, and choose **Upload** in the icon's menu. The browser opens EasyPDM
with a request for a new item:

![EasyPDM in the browser: "Request from the CAD macro" with New item, Duplicate and Attach to existing, and the transfer panel listing the assembly's tree](images/browser-request.png)

**New item** asks for the project and the kind, with the name taken from the file; **Attach to
existing** puts the design on an item that is already there.

![The Add item form for the assembly: project, parent, Part or Assembly, kind, name, STEP and PDF](images/browser-new-item.png)

The design then goes up, and its item number is written into the open design (MitCad's properties,
set **EasyPDM**: item, number, name, revision, file). From then on the next Upload goes straight to
that item, without the browser.

## What goes up

- the design as `<record name>.<revision>.mitcad`, as one file: a design in a MitCad project keeps
  part of its geometry in the project's `.mitcad` folder, so the program sends the file as MitCad's
  `convert --format v2` writes it, whole
- a STEP (unless unticked in the browser), a picture with a transparent background, the 3D view EasyPDM turns in the
  browser ([Turning the model in 3D](https://github.com/pawelcel/EasyPDM/wiki/Using-EasyPDM#turning-the-model-in-3d))
- the mass, when every body has a material in MitCad
- the first drawing as a PDF, when the design has one

![The item in EasyPDM: the picture, the mass and the assembly in the project's tree](images/item-conveyor.png)

## Assemblies

A design that links other designs (MitCad's linked components) is an assembly. Each linked design goes
up first, as an item of its own — new ones through the browser, one after another in the same tab —
then the assembly, with its BOM filled in from how many times each design is placed. The browser's
transfer panel shows the tree as it goes.

![The assembly's BOM and its files: the MitCad design, the STEP and the drawing's PDF](images/item-conveyor-bom.png)

In the file that goes up, the links point at the components' EasyPDM names, and the components in
MitCad's tree are named after them: `56(Carriage).A`, a second copy `56(Carriage).A (1)`. A name you
gave a component yourself stays. Your own file on the disk is never changed by the program, only
the copy it sends; it is changed by MitCad alone.

## New revisions

A released item is not overwritten: Upload asks what changes and starts a new revision with that
comment. An item in review takes no new file until it is decided.

A design saved under another name (File → Save As) still carries its item's number. Upload asks
whether it is a **new version** of that item or **a separate item**.

## Download

**Download** opens EasyPDM in the browser: pick the item. It is saved in the download folder, with its
linked designs for an assembly, and opens in MitCad. The downloaded assembly's links and component
names follow the newest revision of each component. The folder becomes a MitCad project, which MitCad
needs to follow links.

A file in the folder that you have changed since it was downloaded is never overwritten: it is kept
as `… (mine <date>).mitcad` beside the new one, and the program says so.

**Folder…** chooses the download folder once. Until one is chosen, downloads go to
`Documents/EasyPDM/MitCad`.

## Cancel and progress

The browser's transfer panel shows each file as it goes. Its **Cancel** stops an upload or a download
before the next file, and also while the browser is waiting for an item to be chosen; what was sent
already stays in EasyPDM.

## Report a problem

**Report a problem** opens the open design's item in the browser with EasyPDM's report form on it: say
what is wrong and add a photo or a file. What happens next is in
[Report a problem](https://github.com/pawelcel/EasyPDM/wiki/Using-EasyPDM#report-a-problem) on the
EasyPDM wiki. Needs EasyPDM 26.12.18.

## In a terminal

The same commands work without the icon: `easypdm-mitcad help` lists them (`upload FILE`,
`download --item ID`, `report FILE`, `login --server URL`, …).
