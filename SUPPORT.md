# Install, update and keep your notes safe

For how to use each tool and feature, read the [Notevine Help guide](https://bballboydaboss.github.io/notevine-releases/). It is the same guide as in the app.

## Requirements

- An Android tablet with Android 12 or newer. Notevine is made for tablets with a pen. It has not been tested on phones.
- A 64-bit ARM processor (almost every tablet sold since 2019).

## Install

1. Open the [releases page](https://github.com/BBallBoyDaBoss/notevine-releases/releases) on your tablet.
2. In the newest release, download the `.apk` file under **Assets**.
3. Open the file. If Android asks, allow your browser to install apps, then tap **Install**.

To check the file before you install it, compare its SHA-256 checksum with the one in the release notes or in `releases.json`.

## Update

Notevine checks for new versions once a day. When one is out, the update card shows what changed. Tap **Download now**, then **Install**. To check yourself, open **Settings, Help and about** and tap **Check now**. Turn off **Check once a day** in that section to stop the daily check.

- The app checks the file's size, checksum and signature before Android's installer opens.
- The first time, Android asks you to allow Notevine to install apps.
- Updating keeps all your notebooks and settings.

You can install newer public beta builds over your current public beta. Uninstalling deletes the app's private storage.

### Move from alpha 0.9.5 or earlier

The public beta installs alongside the alpha. Keep the alpha installed until you have opened your notebooks in the beta.

- If your notebook folder is visible in Android Files, copy it first. In the beta, open **Settings ? Library and files ? Notebook storage** and choose the copy. The beta reads both `.noteful` and `.notevine` files.
- If the notebooks are stored inside the alpha, export them there as Notevine files, then import those files in the beta.

## Back up your notes

Use at least one of these.

- **A folder on the tablet.** In **Settings, Library and files, Notebook storage**, choose a folder. Notevine saves a `.notevine` copy of each notebook there after you edit it. Copy that folder to a computer or a USB drive from time to time.
- **Export.** From a notebook's menu, export it as a Notevine file (`.notevine`, complete and editable) or as a PDF (for sharing).

## Move to a new tablet

1. On the old tablet, make sure your folder copy is up to date.
2. Install Notevine on the new tablet.
3. Copy your `.notevine` or `.noteful` files to the new tablet and open them with **Import**.

## Coming from another app

Notevine imports Goodnotes, Notability, Notewise, Samsung Notes and OneNote. Open **Import, Bring your notes** and follow the steps for your app. Anything that could not be transferred is listed when the import finishes.

## Recover deleted notes

Deleted notebooks go to the **Bin** in the library first. Open the Bin to restore them. Emptying the Bin deletes them for good.

## Get help

- In the app, tap **Help** for guides and short guided tours.
- Found a bug? Open **Settings, Help and about** and tap **Report a bug**. The form fills in your app version and tablet model.
