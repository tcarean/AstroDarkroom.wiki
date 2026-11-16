Welcome to the Astro Darkroom wiki!

**Astro Darkroom** is a set of six Windows tools for astrophotography, from the frames of the night to the print, and a small launcher, `AstroDarkroom.exe`, that lists them and starts them. This page is the user manual of the launcher, with a short, practical summary of each tool. Each tool also has a longer manual of its own:

- [[DarksCheck]]: the darks
- [[FlatCheck]]: the flats
- [[LightsCheck]]: the lights
- [[ImageVisualCompare]]: two versions of an image, side by side
- [[CopyWcs]]: the plate solve, put back into a processed image
- [[AstroPhotoAnalyzer]]: the finished image, before the print

The tools are made for a night processed in [Siril](https://siril.org), wide-field or deep-sky. Five of them only check: they measure and report, and every verdict comes with the figure behind it and the limit it was compared with. None of them changes, moves or deletes a frame; the few files some of them write are new files of their own. The sixth, CopyWcs, does change a file, the one you choose: it copies the plate solve from one FITS file into another. The limits come from tests with one camera; raw files from other cameras are read too.

The launcher itself measures nothing. It shows which tools are in its folder and their versions, and opens the one you choose.

> **How to read this manual.** The main text needs no special knowledge. Here and there you will find a folded block marked **Technical detail**. Click it to open it: it shows how something works. You can skip every one of them; you do not need them to use the suite. The words used here are explained at the end, in [Words used in this manual](#words-used-in-this-manual). The labels quoted here are the English ones; in Romanian the window says the same things.

## Contents

1. [Before you start](#before-you-start): [what you need](#what-you-need), [the download](#the-download), [unzip and start](#unzip-and-start), [a new version](#a-new-version)
2. [The window](#the-window): [the top band](#the-top-band), [the rows](#the-rows), [the bottom bar](#the-bottom-bar), [the About window](#the-about-window)
3. [The six tools](#the-six-tools): [which tool, when](#which-tool-when), [DarksCheck](#darkscheck-the-darks), [FlatCheck](#flatcheck-the-flats), [LightsCheck](#lightscheck-the-lights), [ImageVisualCompare](#imagevisualcompare-two-versions-side-by-side), [CopyWcs](#copywcs-the-plate-solve-put-back), [AstroPhotoAnalyzer](#astrophotoanalyzer-before-the-print)
4. [The session folder](#the-session-folder)
5. [Starting a tool on its own](#starting-a-tool-on-its-own)
6. [The log](#the-log)
7. [When something goes wrong](#when-something-goes-wrong)
8. [Words used in this manual](#words-used-in-this-manual)

## Before you start

### What you need

- **Windows 10 or 11, 64-bit.** The zip carries .NET, the Microsoft platform the programs are written for, so there is no .NET to install.
- **Siril 1.4.4 or newer** (<https://siril.org>, free), for FlatCheck only. FlatCheck checks the master flat that Siril's preprocessing script makes, and can run that script for you through your Siril. The other five tools run without Siril: DarksCheck and LightsCheck read your camera's own files from folders named the way Siril names them (`darks\`, `lights\`, ...), which you can also make by hand; ImageVisualCompare and AstroPhotoAnalyzer open image files from any program; CopyWcs needs an image that Siril has plate-solved.
- **Microsoft's Visual C++ runtime (x64)**, a set of Microsoft files that many programs use. DarksCheck, FlatCheck and LightsCheck need it to read camera raw files (such as NEF, CR2 or ARW). Most computers already have it. The launcher checks, and tells you when it is missing (see [The top band](#the-top-band)). FITS files are read without it.
- **For FlatCheck: Adobe's lens profiles, installed before its first run.** Install the free [Adobe DNG Converter](https://helpx.adobe.com/camera-raw/using/adobe-dng-converter.html) once, or have Lightroom or Photoshop with Camera Raw, and FlatCheck compares your flats with Adobe's own profile of your lens. Without them it has only the lens profiles it comes with (the lensfun database), which are less reliable, so one of its main checks is too. The steps are in FlatCheck's manual: [Installing Adobe's lens profiles](https://github.com/tcarean/AstroDarkroom/wiki/FlatCheck#installing-adobes-lens-profiles).

### The download

Each version of the suite is one zip, `AstroDarkroom-X.Y.Z-win-x64.zip`, where `X.Y.Z` is the version. Download it from the latest release:

**<https://github.com/tcarean/AstroDarkroom/releases/latest>**

You do not need a GitHub account. Older versions are on the [Releases page](https://github.com/tcarean/AstroDarkroom/releases), each with its own zip.

**Check the download before you unzip it.** In File Explorer, open the folder that holds the zip, click the address bar, type `cmd` and press Enter. A Command Prompt opens in that folder. Type this, with your version in the name:

```
certutil -hashfile AstroDarkroom-X.Y.Z-win-x64.zip SHA256
```

It prints a long line of letters and digits. It must be exactly the line shown on the release page, next to the zip. If it differs, the download broke, or the file is not the one that was published: delete it and download it again.

<details>
<summary><b>Technical detail:</b> what that line is</summary>

The line is the zip's **SHA-256 hash**, a kind of fingerprint. The command reads every byte of the zip and turns them into 64 characters. Change a single byte anywhere and the result changes completely, and nobody knows how to make a different file with the same result. So when your line matches the release page, your zip is, byte for byte, the published one.

The `.sha256` file next to the zip on the release page holds the same value, for programs that check it by themselves.

</details>

### Unzip and start

1. In File Explorer, right-click the zip and choose **Extract All...**. Unzip it into a folder of its own, for example `D:\Programs\AstroDarkroom`. Choose a folder you can write in, and keep it apart from your image folders: the programs write their logs into a `log` folder next to them.
2. Open that folder and start `AstroDarkroom.exe`.

There is no installer. Nothing is added to Windows' list of programs, and there is no .NET to install. To remove the suite, delete its folder.

**What is in the folder.** About 370 files, about 170 MB. Most of them are the libraries the programs share and .NET itself. You only ever start `AstroDarkroom.exe`, the launcher, or one of the tools' windows, whose names end in `.Wpf.exe` (`DarksCheck.Wpf.exe`, `FlatCheck.Wpf.exe`, ...). Keep all the files together: a program copied out of the folder does not start, because its libraries stay behind. You never need `createdump.exe`, which belongs to .NET.

**A shortcut.** To start the launcher from the desktop or the Start menu, right-click `AstroDarkroom.exe` and choose **Pin to Start**, or **Send to**, **Desktop (create shortcut)** (on Windows 11, **Send to** is under **Show more options**). A shortcut works from anywhere: the launcher always looks for the tools in its own folder.

**Windows SmartScreen.** The programs are not signed, so the first time you start them Windows may show "Windows protected your PC". Press **More info**, then **Run anyway**. You can spare yourself this: after you have checked the hash, and before you unzip, right-click the zip, choose **Properties** and, if the window shows an **Unblock** box at the bottom, tick it and press **OK**. The programs you then unzip are no longer marked as downloaded from the internet.

### A new version

Unzip the new zip into a new folder and start the `AstroDarkroom.exe` in it. Once you are happy with it, delete the old folder. Do not unzip a new version over an old one, so that nothing of the old version stays behind.

Your choices are kept: the launcher's language and the tools' settings are stored in your Windows account (under `%LOCALAPPDATA%`), not in the program's folder. The old logs are in the old folder's `log` folder and go away with it.

## The window

[[img/AstroDarkRoom/main.PNG]]

The launcher is one small window: a band at the top, one row per tool, and a bar at the bottom. The screenshot shows version 1.0.0 of the suite, with all six tools in the folder.

### The top band

- **Astro Darkroom 1.0.0**: the name of the suite and its version. Give this version when you ask for help.
- Two lines about the suite: the tools follow the order of the work, from the night's frames to the print, and each one checks or prepares one step.
- A grey line: `Three tools read a Siril session folder; only FlatCheck needs Siril 1.4.4 or newer. Details under About.` The folder is described in [The session folder](#the-session-folder).

**The Visual C++ warning.** When Microsoft's Visual C++ runtime is missing or too old, a yellow line appears under the grey one (the screenshot does not show it):

> Microsoft's Visual C++ runtime is missing or too old, so DarksCheck, FlatCheck and LightsCheck cannot read camera raw files until its latest version is installed: https://aka.ms/vc14/vc_redist.x64.exe

Click the link: your browser downloads Microsoft's installer. Run it, then come back to the launcher: the yellow line goes away by itself, without a restart. If one of the three tools was already open, close it and open it again. The other three tools do not need the runtime, and the three that do still read FITS files without it.

<details>
<summary><b>Technical detail:</b> how the launcher checks the runtime</summary>

The runtime is four files: `vcruntime140.dll`, `vcruntime140_1.dll`, `msvcp140.dll` and `vcomp140.dll`. When it starts, the launcher tries to load each of them the way the three tools load them to read a raw file, and lets go of them at once. If one does not load, the yellow line appears. The 2015 and 2017 versions of the runtime lack one of the four, so they count as too old. While the line is shown, the launcher checks again each time you come back to its window.

To see which version you have: Windows' **Settings**, **Apps**, and look for "Microsoft Visual C++ v14 Redistributable (x64)" or "Microsoft Visual C++ 2015-2022 Redistributable (x64)".

</details>

### The rows

There is one row per tool, in the order of a night's work: the darks, the flats, the lights, then the processed image, its plate solve, and the print. Each row shows:

- the tool's **icon**, the same as its program's;
- its **name**, and two lines on what it does;
- its **version**, the one that went into this suite;
- the **Open** button. Hover it to see the name of the program it starts.

**Open** starts the tool in a window of its own, in the launcher's language. The tool opens empty: you choose the folder or the files there, as its manual explains. Each press opens one more window, so you can have a tool open twice, for example on two nights. You can leave the launcher open or close it: closing it closes none of the tools.

**A dimmed row.** When a tool's program is missing from the folder, its row is dimmed and its **Open** button cannot be pressed. Hover the button: a tip names the missing file, for example `LightsCheck.Wpf.exe is missing`. The other tools still work. To get the missing one back, unzip the whole zip again into a new folder.

**`version unknown`** under a tool's name means that the file `release.json`, which lists the versions, is missing next to the launcher. The tools work all the same.

<details>
<summary><b>Technical detail:</b> how the launcher finds and starts the tools</summary>

The launcher knows the six tools by name; it does not search for them. For each one it looks for one file in its own folder, the folder `AstroDarkroom.exe` is in: `DarksCheck.Wpf.exe`, `FlatCheck.Wpf.exe`, `LightsCheck.Wpf.exe`, `ImageVisualCompare.Wpf.exe`, `CopyWcs.Wpf.exe` and `AstroPhotoAnalyzer.Wpf.exe`. If the file is there, the row is enabled.

**Open** starts that file with one argument, `--lang=en` or `--lang=ro`, and with the suite's folder as its working folder, where the tool finds the files it needs, such as FlatCheck's `lensfun\` folder.

The launcher does not watch its folder while it runs. A file added or removed shows when you switch the language or start the launcher again; pressing **Open** for a file that has gone away shows a message instead.

The versions come from `release.json`, a small text file next to the launcher, written when the suite was built: the suite's version and date and, for each tool, its version.

</details>

### The bottom bar

- On the left, the copyright notice.
- **English** and **Romana**: the language of the launcher. One click changes every text of the window at once. The launcher remembers your choice for the next start; the first start is in English. Every tool you open from then on starts in the same language. A tool that is already open keeps its language until you close it and open it again.
- **Help** (the button with the question mark), or the F1 key: opens this manual in your browser, at [The window](#the-window). The manual is in English, whatever the launcher's language.
- **About**: opens the About window.

### The About window

The About window opens over the launcher. From top to bottom it shows:

- the name and version of the suite, its copyright, and a line on what the launcher is;
- **LICENCE**: the suite is free software, under the GNU General Public License, version 3 or any later version, and comes with no warranty. The full text is in the `LICENSE` file next to the program.
- **THIRD-PARTY COMPONENTS**: what the launcher uses that others wrote (NLog, for its log), with its licence. The whole licence texts of everything the suite's programs use are in `THIRD-PARTY-NOTICES.txt`, next to the program; each tool's own About window lists what that tool uses.
- **REQUIREMENTS**: the four things the tools need, the same as in [What you need](#what-you-need).
- **COMPONENTS**: the date of the release and the version of each tool in it.

**Close**, Enter or Esc closes it. On a small screen the window fits the screen: its cards scroll with the mouse wheel or the arrow keys, and **Close** stays in view.

## The six tools

### Which tool, when

The rows follow the order of a night's work. A typical path, from the camera to the print:

1. **After the night**, put the frames into the folder of the night, the way Siril lays it out (see [The session folder](#the-session-folder)).
2. **The darks: DarksCheck.** Do the darks fit the lights? Did light get in? Did the camera warm up during the series?
3. **The flats: FlatCheck**, once Siril's preprocessing script has made the master flat (FlatCheck can run the script for you). Does the flat hold only the darkening of the lens's corners, and did it correct the lights?
4. **The lights: LightsCheck.** Which frames to leave out of the stack, and why. How the mount tracked. What to change next time.
5. **Stack in Siril**, without the frames LightsCheck rejected. If you want the stars and the nebulae named later, plate-solve the stack.
6. **Process the image**: remove the gradient, the stars, the noise; stretch it. **ImageVisualCompare** shows you what each step changed, side by side.
7. **CopyWcs**, when a processed version lost the plate solve on the way: it copies it back from the solved stack.
8. **Before you print: AstroPhotoAnalyzer.** Will the dark sky keep its shades on paper? How large can you print? Which file should you send?

You do not have to use them all, or in this order: each tool works on its own.

| Tool | What you open | The question it answers | What it writes |
| --- | --- | --- | --- |
| DarksCheck | the folder of a night, or a folder of darks | Do my darks fit my lights? | nothing in your folders; a report where you choose |
| FlatCheck | the folder of a night, after Siril's script | Is my flat good, and did it correct my lights? | a few files of its own in the folder of the night |
| LightsCheck | the folder of a night | Which frames should I leave out, and why? | nothing in `lights\`; a report where you choose |
| ImageVisualCompare | two images: PNG, TIFF or FITS | What changed between these two versions? | nothing |
| CopyWcs | two FITS files | My processed image lost its plate solve: can I get it back? | the processed file, or a new copy of it |
| AstroPhotoAnalyzer | one finished image | Is it ready for print? | only what you ask for: a report, or a new image |

### DarksCheck: the darks

A **dark** is a frame taken with the lens covered, with the same exposure and ISO as the photos of the night. Siril subtracts it from every photo, which takes out what the sensor adds by itself: a faint glow from its own warmth, and the **hot pixels**, single pixels much brighter than the rest. This works well only when the darks match the photos, with the sensor as warm as it was during the night.

**You open** the folder of a night, the one that holds `darks\` (and, if you have them, `biases\` and `lights\`), or a folder of darks you keep for other nights, a **library**.

**You get** nine checks, each ending in a coloured word, green when all is well:

- whether the darks fit your photos, so that Siril can subtract them as they are;
- whether light got into the camera while you took them;
- whether the camera warmed up or cooled down during the series, and which frames to leave out;
- frames noisier than the others, hot and dead pixels, marks that repeat in every frame;
- whether you took enough darks.

It also sums up how warm the sensor was in one number, and proposes a name for the folder that carries it, so that you can pick darks from your library for another night. A night without darks can be checked against a library you choose.

**It changes nothing**: it never writes into the folder you open. **Write the files...** saves a report and tables of figures into a folder you choose. Reading a whole night takes a minute or two, and several gigabytes of memory for a large one.

The manual: [[DarksCheck]].

### FlatCheck: the flats

A **flat** is a frame of an evenly lit surface, taken with the same lens, focus and aperture as the photos of the night. Siril divides every photo by it, which takes out the darker corners every lens makes (the **vignetting**) and the shadows of the dust on the sensor. A flat that also holds uneven light (a panel brighter on one side, the glow of the sky) puts that unevenness into every photo it corrects.

**You open** the folder of a night, after Siril's preprocessing script has run on it: FlatCheck finds the master flat the script wrote. If there is none yet, **Run in Siril** runs the script for you, through your own Siril, without opening it.

**You get**, on six tabs:

- **Structure**: does the master flat hold only the lens's vignetting, and are its corners as dark as the lens's published profile says?
- **End to end**: did the flat really correct your photos?
- **Exposure**: was a flat exposed right?
- **Histogram**: the flat brightened hard, the way Siril's histogram view shows it, so that any unevenness stands out;
- **Synthetic**: a flat made from the lens's profile, and how far yours is from it;
- **Split**: if you turned the camera between groups of flats, what the turning cancelled and what it did not.

**It writes** a few files of its own into the folder of the night (its report, a picture, your choices for that folder). It never changes a frame.

The manual: [[FlatCheck]].

### LightsCheck: the lights

The **lights** are the photos of the sky themselves. LightsCheck is made for a camera on a tracking mount.

**You open** the folder of a night, with the lights in `lights\` (camera raws or FITS) and, if you have them, the biases in `biases\`.

**You get** the answers to the questions of the morning after:

- which frames to leave out of the stack, each with its reason, such as trailed stars;
- did the focus hold, did dew form on the lens?
- were the exposures long enough?
- did you dither often enough to avoid walking noise?
- how much did the mount drift, and how good was the polar alignment?
- what to change next time.

**It changes nothing** in `lights\` or `biases\`. **Write the files...** saves a report, a table with every figure of every frame, and the list of frames to leave out, so that you can untick them in Siril before you stack.

The manual: [[LightsCheck]].

### ImageVisualCompare: two versions side by side

**You open** two versions of the same image, as PNG, TIFF or FITS files: before and after removing the stars, two background extractions, two stretches, a 16-bit export against an 8-bit one.

**You get** the two images one over the other, with a vertical line you drag: version A on its left, version B on its right, always at the same zoom and at the same place. For the pixel under the mouse pointer, it shows the red, green and blue values in both images at once, so a difference of one or two levels in a dark sky, which the eye cannot see, becomes a number you can read. For a stack straight out of Siril, which looks black, two of Siril's views, Histogram and False colours, bring out a gradient you would not see otherwise. Two images of different sizes are compared on a common canvas, after it asks you.

**It changes nothing**: it never saves an image.

The manual: [[ImageVisualCompare]].

### CopyWcs: the plate solve, put back

When Siril **plate-solves** an image, it works out exactly which part of the sky the image shows, and writes the answer into the FITS file. With it, Siril can write the names of the stars and the nebulae over the image. Some programs you process the image with later save it without that answer: the pixels are all there, but the image no longer knows where it is in the sky. Solving it again is not always possible; an image without stars, for one, cannot be solved.

**You open** two FITS files of the same size: the image Siril plate-solved, and the processed version of it.

**You get** a preview of what it would copy, then the copy itself: into the processed file, or into a new file under a name you choose. Every pixel stays exactly as it was. CopyWcs refuses two images of different sizes, or a processed image that is the mirror image of the solved one, unless you tell it to go on. It cannot see every flip, so check the result in Siril.

Afterwards Siril can name the stars and the nebulae on the processed image again, and AstroPhotoAnalyzer can find the dark nebulae in it.

The manual: [[CopyWcs]].

### AstroPhotoAnalyzer: before the print

An astrophoto that looks good on screen can disappoint on paper. A paper's black is only as deep as its ink: every tone darker than it prints as the same flat black, and the sky of an astrophoto sits right in that zone.

**You open** one finished image, stretched and edited, as you would send it to print: TIFF, PNG or FITS. If you have them, also give it the **ICC profile** of the paper the lab prints on, and the plate-solved FITS the image came from.

**You get** a report, in the order you make the decisions:

- which file to send to the lab: TIFF or JPEG, 8 or 16 bits;
- whether the dark sky and the dust clouds keep their shades on paper, and how much to lift the background if they do not;
- whether the sky has a colour cast, and whether the corners and the edges are even;
- how large you can print before the stars stop looking like points;
- whether the image has too much or too little noise reduction for a print;
- with the paper's profile: what the paper does to the colours and the tones (the **soft proof**), and the colours it cannot print, brought within its reach.

It also suggests contrast curves you can look at and save.

**It changes nothing** in your image. It writes a new file only when you ask for one: the report, the image with a suggested curve, or the image with its colours fitted to the paper. You make the file for the lab yourself, in Siril or in your editor.

The manual: [[AstroPhotoAnalyzer]].

## The session folder

DarksCheck, FlatCheck and LightsCheck open the folder of one night, laid out the way Siril and its preprocessing scripts lay it out:

```
MySessionFolder\
    lights\     the light frames: camera raws or FITS
    darks\      the darks
    flats\      the flats
    biases\     the biases (offsets)
    process\    what Siril's scripts write: pp_flat_stacked.fit, pp_light_00001.fit, ...
    masters\    the masters, for the scripts that come with Siril 1.4
```

You can make these folders by hand; you do not need Siril for that. Only what is inside `process\` and `masters\` comes from Siril's scripts, and only FlatCheck needs it.

Each of the three uses a different part of it:

| Tool | What it reads |
| --- | --- |
| DarksCheck | `darks\`, required; `biases\` and `lights\` if they are there. Or a folder of darks on its own, a library. |
| FlatCheck | the master flat `pp_flat_stacked.fit`, in `process\` or `masters\`; the calibrated lights `pp_light_*.fit` in `process\`; a raw flat from `flats\` |
| LightsCheck | `lights\`, required (or the frames directly in the folder); `biases\` if it is there |

ImageVisualCompare, CopyWcs and AstroPhotoAnalyzer open image files, wherever they are. Each tool's manual says exactly what it looks for.

## Starting a tool on its own

Each tool is a program of its own in the suite's folder, and starts without the launcher too:

| Tool | Program |
| --- | --- |
| DarksCheck | `DarksCheck.Wpf.exe` |
| FlatCheck | `FlatCheck.Wpf.exe` |
| LightsCheck | `LightsCheck.Wpf.exe` |
| ImageVisualCompare | `ImageVisualCompare.Wpf.exe` |
| CopyWcs | `CopyWcs.Wpf.exe` |
| AstroPhotoAnalyzer | `AstroPhotoAnalyzer.Wpf.exe` |

Started on its own, a tool speaks English. For Romanian, add `--lang ro`, for example in a shortcut whose target ends in `LightsCheck.Wpf.exe --lang ro`. Each manual says what else a tool takes when you start it this way, such as the folder or the files to open right away.

## The log

The launcher keeps a log of what it did, for the day something goes wrong: `AstroDarkroom.log`, in a folder `log` next to `AstroDarkroom.exe`. The tools that keep a log write it into the same folder, each under its own name (`FlatCheck.Wpf.log`, `LightsCheck.Wpf.log`, ...). So one folder tells the whole story, from the click in the launcher to the tool it opened.

**To report a problem**, zip the whole `log` folder and attach it, with the version shown in the launcher's title. The logs hold the paths of the folders and files that were used, which may show your Windows user name, and the figures the tools measured; never your images. Read them before you send them if that matters to you.

When the program's folder cannot be written, for example under `C:\Program Files`, the launcher's log goes to `%LOCALAPPDATA%\AstroDarkroom\log` instead, and each tool's to a folder of its own name there. Each log keeps at most five files of 1 MB, deleting the oldest.

<details>
<summary><b>Technical detail:</b> more or less in the launcher's log</summary>

The environment variable `ASTRODARKROOM_LOG` sets how much the launcher writes: `off`, `fatal`, `error`, `warn`, `info`, `debug` (the default) or `trace`, from nothing to everything. `off` writes no log at all. To set it for your Windows account, type this in a Command Prompt, then start the launcher again:

```
setx ASTRODARKROOM_LOG warn
```

It sets the launcher's log only. A program that is already open keeps the setting it started with, and so do the tools a launcher opens if it was already open: close the launcher before you change the setting, and start it again after.

</details>

## When something goes wrong

| What you see | What to do |
| --- | --- |
| The line `certutil` prints is not the one on the release page | Delete the zip and download it again. |
| "Windows protected your PC" when you start a program | Press **More info**, then **Run anyway**. To avoid it, unblock the zip before you unzip it: see [Unzip and start](#unzip-and-start). |
| A program of the suite does not start at all | Its files must stay together. Start it from the folder you unzipped, or from a shortcut to it, never from a copy of the `.exe` alone. |
| A yellow line about Microsoft's Visual C++ runtime | Click its link, install the runtime and come back to the launcher. Close and open again any of the three tools that was open. |
| A dimmed row; its button's tip says `... is missing` | That tool's program is not in the folder: it was deleted or moved, or an antivirus put it in quarantine. Unzip the whole zip again into a new folder. |
| `version unknown` on the rows | `release.json` is missing next to the launcher. The tools work all the same; unzip the zip again to see the versions. |
| A message `... could not start: ...` after **Open** | Windows refused to start the tool; the message says why. Often it is an antivirus. Unzip the zip again, unblocked, into a new folder. |
| A tool speaks English although the launcher is in Romanian | It was started on its own, not from the launcher. Open it from the launcher, or add `--lang ro` (see [Starting a tool on its own](#starting-a-tool-on-its-own)). |
| A tool you opened before switching the language still speaks the old one | Close it and open it again from the launcher. |

## Words used in this manual

- **Light**: a photo of the sky, one of the frames of the night.
- **Dark**: a frame taken with the lens covered, with the same exposure and ISO as the lights. It holds only what the sensor adds by itself.
- **Bias** (also called an offset): a frame with the lens covered and the shortest exposure the camera allows. It holds what the sensor gives without light and without time.
- **Flat**: a frame of an evenly lit surface, taken with the same lens, focus and aperture as the lights.
- **Master**: the frames of one kind combined by Siril into one, such as the master dark or the master flat, with much less noise than any single frame.
- **Stack**: the lights, aligned and combined into one image, with much less noise than any single light.
- **Session folder**: the folder of one night, with `lights\`, `darks\`, `flats\` and `biases\`, the way Siril lays it out.
- **Library**: a folder of darks kept for other nights.
- **Raw file**: the camera's own file, such as NEF (Nikon), CR2 or CR3 (Canon), ARW (Sony).
- **FITS**: the file format of astronomy, the one Siril works in. Its header, a few lines of text before the pixels, can hold how the photo was taken and where it is in the sky.
- **Linear and stretched**: an image straight out of Siril's stacking is linear: it looks almost black, because its faint parts sit near zero. Stretching brightens those faint parts so the eye can see them.
- **Plate solve**: Siril works out exactly which part of the sky an image shows, and writes it into the FITS file. These lines are called the WCS.
- **Vignetting**: the darker corners every lens makes.
- **Dithering**: moving the mount a little between frames, so that the sensor's own flaws do not land on the same spot of the sky in every frame. Without it, a stretched stack can show streaks, the **walking noise**.
- **ICC profile**: a file that describes how one printer prints on one paper. Print labs publish theirs for download.
- **Soft proof**: a preview, on the screen, of how the image will look on paper.
- **Visual C++ runtime**: a set of Microsoft files that many Windows programs use, and that three tools of the suite need to read camera raw files.
