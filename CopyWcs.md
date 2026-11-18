This page is the user manual of **CopyWcs**, one of the tools of the Astro Darkroom suite. It explains in plain words what the program does, what it needs, and what each part of its window does.

CopyWcs puts a plate solve back into an image that lost it.

When Siril plate-solves an image, it works out exactly which part of the sky the image shows. It writes the answer into the FITS file as a few dozen short lines of text, at the start of the file, before the pixels. With them, Siril can write the names of the stars and nebulae over the image, and other programs know where the image belongs in the sky. Together these lines are called the **WCS** (World Coordinate System).

The trouble comes later. You take the stacked image through other programs: you remove the gradient, reduce the noise, take the stars out, stretch it. Some programs save the result without those lines. The pixels are all there, but the image no longer knows where it is in the sky. Solving it again is not always possible: an image without stars, for one, cannot be plate-solved.

CopyWcs copies those lines from the solved image into the processed one. It changes nothing else: every pixel of the processed image stays exactly as it was. It is a small tool: one window, two files, two buttons.

CopyWcs does not plate-solve anything itself, and it never looks at the pixels. It trusts that the two files hold the same picture, pixel for pixel. It checks that they are two different files, that they have the same size and, when the processed image holds a plate solve of its own, that it is not the mirror image of the solved image's. So after a copy, check the result by eye (see [Checking the result](#checking-the-result)).

The screenshot shows a real image, taken with a lens of about 20 mm, stacked and plate-solved in Siril 1.4.4, and a processed version of the same image.

> **How to read this manual.** The main text needs no special knowledge. Here and there you will find a folded block marked **Technical detail**. Click it to open it: it shows how something works, sometimes with a formula. You can skip every one of them; you do not need them to use CopyWcs. The words the program uses are explained at the end, in [Words used in CopyWcs](#words-used-in-copywcs). The labels quoted here are the English ones; in Romanian the window says the same things.

## Contents

1. [Before you start](#before-you-start)
2. [Copying a plate solve, in short](#copying-a-plate-solve-in-short)
3. [The two files](#the-two-files)
4. [The window](#the-window): [the top band](#the-top-band), [the two files](#plate-solved-source-and-destination), [where to write](#write-into-the-destination-or-a-new-file), [the two options](#the-two-options), [Preview and Copy](#preview-and-copy), [the result](#the-result)
5. [What CopyWcs copies](#what-copywcs-copies)
6. [What happens to your files](#what-happens-to-your-files)
7. [Checking the result](#checking-the-result)
8. [When something goes wrong](#when-something-goes-wrong)
9. [Words used in CopyWcs](#words-used-in-copywcs)
10. [The console version](#the-console-version)

## Before you start

### What you need

- **Windows 10 or 11, 64-bit.**
- **The Astro Darkroom suite.** Download the zip from the [latest release](https://github.com/tcarean/AstroDarkroom/releases/latest), unzip it into any folder and start `AstroDarkroom.exe`. There is nothing to install. The programs are not signed, so the first time you start them Windows SmartScreen may ask whether to run them.
- **Two FITS files**: the image Siril plate-solved, and the same image after processing (see [The two files](#the-two-files)).

That is all. CopyWcs reads only FITS files, so it does not need the Visual C++ runtime that the suite's tools for camera raw files need. It does not need Siril either: you need Siril only to make the plate solve in the first place.

### Starting CopyWcs

- **From the launcher:** press **Open** on CopyWcs's row in `AstroDarkroom.exe`. CopyWcs opens in the launcher's language, English or Romanian.
- **On its own:** start `CopyWcs.Wpf.exe` from the suite's folder. It speaks English. For Romanian, start it with `--lang ro`, for example from a shortcut whose target ends in `CopyWcs.Wpf.exe --lang ro`. You can also give it the two files, the solved one first, and they fill the two boxes:

```
CopyWcs.Wpf.exe --lang ro "D:\Astro\MySessionFolder\result.fit" "D:\Astro\MySessionFolder\result_starless.fit"
```

A name that is not an existing file is left out, and so is any file after the second; the window opens all the same.

> **Tip: CopyWcs in the "Send to" menu.** Press Win+R, type `shell:sendto` and press Enter. In the folder that opens, right-click, choose **New**, **Shortcut**, point it to `CopyWcs.Wpf.exe` (add ` --lang ro` after it for Romanian) and name it CopyWcs. From then on, select the two FITS files in File Explorer, right-click them and choose **Send to**, **CopyWcs**: the window opens with both boxes filled. Windows decides which of the two files comes first, so check that the solved image is in the top box.

## Copying a plate solve, in short

1. **Start CopyWcs.** The window opens with empty boxes, or with the two files you gave it.
2. **Choose the solved image.** Press **Browse...** next to **Plate-solved source (FITS)** and choose the image Siril plate-solved. The line under the box should end in `plate-solved`.
3. **Choose the processed image.** Press **Browse...** next to **Destination (FITS)**. The line under the box shows its size. It must be the same as the source's.
4. **Choose where to write.** **Write into the destination** (the default) adds the plate solve to the processed file itself. **Write a new file** leaves the processed file as it is, and writes a copy of it with the plate solve, under a name you choose.
5. **Press Preview.** CopyWcs lists the lines it would copy, and writes nothing. You can skip this step; it only shows what Copy would do.
6. **Press Copy.** CopyWcs writes the file and says `Copied 72 keys into ...` (the number depends on the plate solve).
7. **Check the result.** Open it in Siril and see that the names of the objects fall on the right objects (see [Checking the result](#checking-the-result)).

Copying a large image takes a moment. Meanwhile **Preview** and **Copy** are grey, and the window does not freeze. If you close the window meanwhile, it waits for the copy to end, then closes by itself (see [Preview and Copy](#preview-and-copy)).

## The two files

CopyWcs needs two FITS files and nothing else. There is no folder layout to follow: the two files can sit in the same folder or in different ones, anywhere.

| File | What it is | What CopyWcs does with it |
| --- | --- | --- |
| **Plate-solved source** | The image Siril plate-solved: usually the stack, saved after the plate solve. | Reads its plate solve, and the lines about the camera and the lens. Never changes it. |
| **Destination** | The same image after processing in other programs, saved as FITS. | Gives it the plate solve, or gives it to a copy of it (see [Write a new file](#write-into-the-destination-or-a-new-file)). Its pixels are kept exactly as they are. |

A few rules:

- **Both are FITS files**, usually ending in `.fit`, `.fits` or `.fts`. A TIFF, PNG, JPEG or XISF file cannot be used. If your program can save FITS, save the result as FITS.
- **Two different files.** The source and the destination must be two files, and a new file must be neither of them. CopyWcs looks at the files themselves, not at how their names are written: `Stack.fit` and `stack.fit` are one file for Windows. Given the same file twice, it refuses the copy and writes nothing (see [When something goes wrong](#when-something-goes-wrong)).
- **The same picture, pixel for pixel.** The destination must be the solved image after changes that leave every pixel where it was: removing the gradient, reducing the noise, removing the stars, stretching, changing the colours, sharpening. Not after a change that moves the pixels: cropping, resizing, rotating, mirroring (flipping), or lining it up on another image.
- **CopyWcs checks the size, and a mirror when it can.** It compares the width and the height of the two images, and refuses to copy when they differ. When the processed image holds a plate solve of its own, CopyWcs also compares the two plate solves, and refuses to copy when one is the mirror image of the other (see [Checking the result](#checking-the-result)). Otherwise a mirror, or a turn by 180 degrees, keeps the size and goes unseen. This is why you check the result by eye.
- **Crop first, then plate-solve.** If you want to crop the image, crop it before the plate solve and solve the cropped image. A crop made after the plate solve changes the size, and CopyWcs refuses the copy.
- **Bit depth and colour do not matter.** The destination may be saved in another bit depth (16 or 32 bits), or in black and white while the source is in colour. CopyWcs compares only the width and the height, and keeps the destination's pixels as they are.

The usual way from the night to the copy:

1. Stack the night in Siril.
2. Plate-solve the stack with Siril's Image Plate Solver, then save it, so that the plate solve is written into the file. Keep this file: it is your source.
3. Process the image in the programs you use. Each time you save, save as FITS, and do not crop, resize, rotate or mirror the image. The FITS that comes out at the end is your destination.
4. Copy the plate solve with CopyWcs, then check the result in Siril.

> **Why not plate-solve the processed image again?** You can, as long as it still has stars. An image without stars (after StarNet, for example) cannot be plate-solved at all: CopyWcs gives it the plate solve of the image it came from.

## The window

CopyWcs has no tabs: everything is on one page. From top to bottom: the band with the program's name, the two files, where to write the result, two options, the two buttons, and the result of the last **Preview** or **Copy**.

[[img/CopyWCS/main.PNG]]

In the screenshot both files are 5837 × 3867 pixels, and **Preview** has just listed the 72 lines that **Copy** would write.

### The top band

- **On the left**: the program's name and version (`copywcs 1.0.0`) and the copyright.
- **In the middle**: one sentence on what CopyWcs does.
- **On the right**, two buttons. The screenshot was taken before the first was added.
  - **Help** (the button with the question mark), or the F1 key, opens this manual in your browser, at the section about what the window shows: [The window](#the-window) before a **Preview** or **Copy**, [The result](#the-result) after one, and [When something goes wrong](#when-something-goes-wrong) when the result is **Refused** or holds a warning. The manual is in English, whatever the window's language.
  - **About** shows the version, the licence (CopyWcs is free software, under the GNU GPL version 3), and the one part written by others that CopyWcs uses: NLog, which writes the log. **Close**, Enter or Esc closes it.

### Plate-solved source and destination

**Plate-solved source (FITS)** is the solved image; **Destination (FITS)** is the processed one. For each of them:

- **Browse...** opens a window to choose the file. It starts in the folder of the file already in the box, and shows the FITS files; choose **All files** at the bottom to see every file.
- You can also type or paste the path into the box. A path copied with File Explorer's **Copy as path** comes with quotation marks around it; CopyWcs takes them off.
- Under the box, as soon as the file is found, CopyWcs shows what it read in it:
  - `Source: 5837 x 3867, plate-solved`: the width and the height in pixels, and that the file holds a plate solve. `not plate-solved` means it holds none: you probably chose the image from before the plate solve.
  - `Destination: 5837 x 3867`: the width and the height. `already plate-solved` is added when the file already holds a plate solve, as in the screenshot: after a copy into it, for example (see [What happens to your files](#what-happens-to-your-files)).
  - No line at all: the path does not name a file (check it), or the file is not a FITS image (then **Preview** says why).
- Compare the two sizes. They must be the same.

### Write into the destination, or a new file

- **Write into the destination** (the default): the processed file itself receives the plate solve. Its pixels stay exactly as they are.
- **Write a new file**: the processed file stays as it is, and CopyWcs writes a new file: the processed image with the plate solve. Write its path in the box under the two choices, or press the **Browse...** next to it, which starts in the destination's folder. Choose a new name: **Browse...** asks before it replaces a file that exists, but a path you type yourself is not checked, and a file with that name is replaced without a question. The new file may be neither the source nor the destination: CopyWcs refuses a name that leads to either of them.

The new file's box and its **Browse...** stay grey while **Write into the destination** is chosen, as in the screenshot. **Write a new file** is the safer choice the first time, or whenever you want to keep the processed file exactly as it was.

### The two options

**Copy the optical metadata too (FOCALLEN, XPIXSZ, ...)**, on at the start.

- **On:** besides the plate solve, CopyWcs copies the lines the source has about the camera, the lens and the target: the focal length, the size of a pixel, the binning, where the telescope pointed, the target's name, the place, the date and time, the camera and the telescope. If you ever plate-solve the image again, Siril starts from the focal length and the pixel size written there.
- **Off:** only the plate solve is copied.

On a Siril plate solve of a stack of camera raw files, such as the screenshot's, that is 61 lines of plate solve and 11 of these lines: 72 in all.

**Continue even when the dimensions differ or the image is mirrored**, off at the start. In the screenshot, taken before it was renamed, it reads **Continue even when the dimensions differ**.

- **Off:** CopyWcs refuses to copy when the two images are not the same size, or when the processed image's own plate solve is the mirror image of the solved image's. Either way the copied plate solve would point the wrong way.
- **On:** CopyWcs copies anyway, and shows a warning.

Leave it off. Turn it on only when you know why the sizes differ, or why the two plate solves face opposite ways, and you know that every pixel of the destination still sits where it sat in the solved image. Then check the result with extra care. The messages call this option `--force`, its name in the console version.

<details>
<summary><b>Technical detail:</b> when a copy between two sizes can still be right</summary>

A plate solve counts the pixels from the first pixel of the file: column 1, row 1. It holds for the destination when the pixel at column x, row y of the destination shows the same point of the sky as the pixel at column x, row y of the solved image. That stays true when pixels were only cut away, or added, after the last column or after the last row of the file. It is false for any change at the start: 100 columns cut at the start move every pixel by 100. Which edge of the picture holds the first row depends on how a program shows a FITS file, so check the result by eye.

</details>

### Preview and Copy

- **Preview** lists the lines CopyWcs would copy, and writes nothing.
- **Copy** copies them and writes the file.

Both are grey until both boxes name files that exist and, with **Write a new file**, until the new file's box is filled in. Both are grey while a copy runs.

**Closing the window during a Preview or a Copy** does not cut it short. The window greys and takes no more clicks until it is done, a second or so for a stack of a few hundred MB, then closes by itself. The file is written whole, or, when the write fails, not at all. Logging off or shutting Windows down does not wait: the file the copy would have replaced keeps every byte, or is replaced whole when the copy ends first (see [What happens to your files](#what-happens-to-your-files)).

### The result

The card under the buttons shows the result of the last **Preview** or **Copy**. It does not follow your changes: after you change a file or an option, press **Preview** again.

**After Preview**, as in the screenshot: the heading `Keys that would be copied (72):`, then the lines themselves, one per line, as they will be written into the file. A text too long for one line, such as a long target or telescope name, goes on in lines named `CONTINUE` under it; they are listed under their line, and the heading counts the names, not the lines. The list scrolls down, and sideways for long lines. Each line holds a name, an `=` sign, a value and, after the `/`, a short comment. You do not need to read them. In short: the first ones say where the image points in the sky, how much sky a pixel covers and how the picture is turned; the many lines whose names start with `A_`, `B_`, `AP_` and `BP_` describe how the lens bends the image towards its edges; the last ones are the details about the camera and the lens (see [What CopyWcs copies](#what-copywcs-copies)). When the processed image holds old plate-solve lines that the solved image does not have, one more line under the list names them, for example `Old plate-solve keys of the destination that would be dropped (4): CD1_1, CD1_2, CD2_1, CD2_2` (see [What happens to your files](#what-happens-to-your-files)).

**After Copy**: the lines that were copied, then the line naming the old lines removed, when there were any (`Dropped 4 old plate-solve keys of the destination: ...`), then two lines:

- `Copied 72 keys into E:\...\image.fit.`: how many lines were copied, and into which file.
- `Check the annotation by eye: if the image was mirrored or flipped during processing, the copied WCS will be wrong without any error.` See [Checking the result](#checking-the-result).

After a copy into the destination, the line under **Destination (FITS)** reads `already plate-solved`.

**Refused**, in red: the copy was not done, and the line under it says why (see [When something goes wrong](#when-something-goes-wrong)). The destination is as it was.

**A line in yellow, starting with `WARNING:`**: something you should know; the copy went on.

<details>
<summary><b>Technical detail:</b> what the first lines of the screenshot say</summary>

| Line | What it says |
| --- | --- |
| `CTYPE1 = 'RA---TAN-SIP'`, `CTYPE2 = 'DEC--TAN-SIP'` | The image's two axes follow right ascension and declination. The sky is laid flat around the middle of the image the way a pinhole camera does it (TAN, the gnomonic projection), with a correction for the lens's distortion (SIP). |
| `CUNIT1`, `CUNIT2 = 'deg'` | The coordinates are in degrees. |
| `CRPIX1 = 2919.5`, `CRPIX2 = 1934.5` | The reference pixel: column 2919.5, row 1934.5, near the middle of the 5837 × 3867 image. |
| `CRVAL1 = 271.591632091`, `CRVAL2 = -10.8305398402` | Where the reference pixel points: right ascension 271.59° (18 h 06 min 22 s), declination −10.83° (−10° 49′ 50″). |
| `CDELT1 = -0.0115783170200927`, `CDELT2 = 0.0115854719143385` | How much sky one pixel covers: 0.0116°, that is 41.7″. The full Moon would be about 45 pixels wide. The minus sign: right ascension grows to the left, as on a sky chart. |
| `PC1_1`, `PC1_2`, `PC2_1`, `PC2_2` | How the picture is turned against the north: here by about 8°. |
| `EQUINOX = 2000.` | The coordinates are those of the year 2000, as in the star catalogues. |
| `LONPOLE = 180.` | A detail of how the sky is laid flat. |
| `A_ORDER = 3`, `B_ORDER = 3`, `AP_ORDER = 3`, `BP_ORDER = 3` | The lens's distortion is described by four polynomials of degree 3: `A` and `B` from a pixel to the sky, `AP` and `BP` back. Their coefficients follow, in the lines `A_0_0` to `BP_3_0`. |

</details>

## What CopyWcs copies

CopyWcs copies two groups of lines, and only those the source has:

- **The plate solve**: where the image points in the sky, how much sky a pixel covers, how the picture is turned, how the sky is laid flat, how the lens bends the image towards its edges, and Siril's mark that the image is plate-solved.
- **The details about the camera and the lens**, when **Copy the optical metadata too** is on: the focal length, the size of a pixel, the binning, where the telescope pointed, the target's name, the place, the date and time, the camera and the telescope.

Each line is copied exactly as the source holds it: the value, the spacing and the comment. CopyWcs rewrites nothing and rounds nothing. A text too long for one line, a target's or a telescope's name of more than 68 characters, goes on in `CONTINUE` lines right under it: CopyWcs copies them with their line, and when it replaces a long text of the destination's, that text's own `CONTINUE` lines go with it, so nothing of the old text stays.

CopyWcs adds one line of its own after them: `HISTORY WCS copied from <the source's file name>`, so that the file remembers where its plate solve came from. This line is in English in both languages. A letter with a diacritic in the name is written without its mark (`Nebula.fit` for a file named Nebulă.fit), because the FITS standard allows only plain letters there.

<details>
<summary><b>Technical detail:</b> the full list of names</summary>

CopyWcs looks for these names, in this order, and copies those the source has, each once:

| Names | What they hold |
| --- | --- |
| `WCSAXES` | how many axes the plate solve describes |
| `CTYPE1`, `CTYPE2` | the coordinates and the projection (`RA---TAN-SIP`: right ascension, a flat projection, with the lens's distortion) |
| `CUNIT1`, `CUNIT2` | the unit of the coordinates |
| `CRPIX1`, `CRPIX2` | the reference pixel |
| `CRVAL1`, `CRVAL2` | its right ascension and declination |
| `CDELT1`, `CDELT2` | the size of a pixel on the sky |
| `CROTA1`, `CROTA2` | the turn of the picture, as one angle (an older form) |
| `CD1_1`, `CD1_2`, `CD2_1`, `CD2_2` | the size and the turn together, in one table of four numbers (the form some other programs use) |
| `PC1_1`, `PC1_2`, `PC2_1`, `PC2_2` | the turn, with `CDELT` for the size (Siril's form) |
| `EQUINOX`, `RADESYS` | the frame of the coordinates (the year 2000) |
| `LONPOLE`, `LATPOLE` | details of the projection |
| `A_ORDER`, `B_ORDER`, `AP_ORDER`, `BP_ORDER` | the degree of the distortion polynomials |
| `PLTSOLVD` | Siril's mark that the image is plate-solved |
| every `A_p_q`, `B_p_q`, `AP_p_q`, `BP_p_q` (`A_0_2`, `BP_3_0`, ...) | the coefficients of the distortion polynomials, in the source's order |
| `FOCALLEN`, `FOCAL` | the focal length, in mm |
| `XPIXSZ`, `YPIXSZ` | the size of a pixel, in µm |
| `XBINNING`, `YBINNING` | the binning |
| `OBJCTRA`, `OBJCTDEC`, `RA`, `DEC` | where the telescope pointed |
| `OBJECT` | the target's name |
| `SITELAT`, `SITELONG`, `SITEELEV` | the place: latitude, longitude, altitude |
| `DATE-OBS` | when the observation started |
| `INSTRUME`, `TELESCOP` | the camera, and the telescope or the lens |

The first 30 names and the coefficients are the plate solve; the last 17 names are the details about the camera and the lens. A plate solve uses only one of the three forms of size and turn; the list holds all three, so that a plate solve made by another program is copied whole too. CopyWcs was checked on Siril's plate solves: on a Siril 1.4.4 plate solve of a stack of camera raw files, it finds 21 names of the first group, 40 coefficients (four polynomials of degree 3) and 11 details about the camera and the lens.

</details>

<details>
<summary><b>Technical detail:</b> how the plate solve points a pixel at the sky</summary>

The plate solve pins the image to the sky at one pixel, the reference pixel `CRPIX1`, `CRPIX2`, which points at `CRVAL1`, `CRVAL2` (right ascension and declination, in degrees). Every other pixel is placed from there. For the pixel at column x, row y:

```
u,  v  = x − CRPIX1,  y − CRPIX2                its distance from the reference pixel, in pixels
u′     = u + Σ A_p_q · u^p · v^q                 the lens's distortion taken out (SIP),
v′     = v + Σ B_p_q · u^p · v^q                 summed over p + q ≤ 3 here
ξ      = CDELT1 · (PC1_1 · u′ + PC1_2 · v′)      turned and scaled: degrees on a flat map
η      = CDELT2 · (PC2_1 · u′ + PC2_2 · v′)      of the sky, centred on CRVAL1, CRVAL2
```

The TAN projection then wraps the flat map onto the sphere of the sky around `CRVAL1`, `CRVAL2`, which gives the pixel's right ascension and declination. The `AP_p_q` and `BP_p_q` coefficients make the trip back, from a point of the sky to its pixel: that is what Siril needs to write a catalogue's names over the image.

This is also why the two images must match pixel for pixel. In the screenshot a pixel covers 41.7″. Had 100 columns been cut from the left of the processed image, every name would land 100 pixels away from its object: 100 × 41.7″ = 69.5′, more than a degree, or two full Moons side by side.

</details>

## What happens to your files

- **The source is only read.** CopyWcs never changes it.
- **The destination's pixels are not touched.** CopyWcs copies them as they are, without looking at them, and the same goes for everything else that follows the text at the start of the file.
- **The file is written whole before it takes its place**, whichever way you write. CopyWcs first writes it beside its final place, under the final name followed by `.copywcs-`, eight random letters and digits, and `.tmp` (`result.fit.copywcs-3f9a0c1e.tmp`). Only at the end does that file take the place of the destination, or of the file already at the new file's name. If anything goes wrong on the way (the folder is missing, the disk fills up, a drive drops), the files stay as they were and the temporary file is removed. So the disk needs, for a moment, as much free space again as the file takes. A file of yours with a similar name, such as `result.fit.tmp`, is never touched.
- **Write a new file:** the destination stays exactly as it was. The new file holds its pixels and its own lines, plus the lines copied. A file already at the new file's name is replaced only once the new file is whole.
- **A file that is replaced becomes a new file.** The destination, or a file at the new file's name, is replaced by the file CopyWcs wrote: it does not keep its creation date, its attributes (Hidden, for example) or permissions of its own, and a symbolic link is replaced by the file itself. In a folder where you may change files but not create new ones, CopyWcs cannot write at all.
- **The destination's old plate-solve lines go.** When the processed image already holds a plate solve, its plate-solve lines that the solved image does not have are removed before the copy, so that the file holds one plate solve, the solved image's. A leftover could hide the copied plate solve: another program may describe the size and the turn of the image with lines named `CD1_1` to `CD2_2`, where Siril uses `CDELT1`, `CDELT2` and `PC1_1` to `PC2_2`, and Siril reads the `CD` lines first. **Preview** and **Copy** name the lines removed.
- **The destination's checksum goes.** Some programs, the SyQon CLI among them, end the header with a `CHECKSUM` line: a sum that lets a program check that the file is intact. A copy changes the header, so that sum would no longer match, and a program that checks it would take the file for damaged; CopyWcs removes the line. `DATASUM`, the sum of the pixels alone, stays: the pixels are not touched. Siril checks neither. **Preview** and **Copy** do not mention it.
- **The destination's other lines stay.** A copied line takes the place of the destination's line of the same name; a line the destination did not have is added. Every other line of the destination stays as it was: the lines about the camera and the lens are never removed.
- **Copying twice does no harm.** The lines are replaced by the same ones; each copy only adds one more `HISTORY` line.
- **Nothing else is written**, apart from the log (see [When something goes wrong](#when-something-goes-wrong)). CopyWcs remembers nothing from one start to the next.

> **A destination that is already plate-solved.** When the line under **Destination (FITS)** says `already plate-solved`, a copy replaces that plate solve whole with the solved image's, its old lines removed as above. CopyWcs refuses one case: when the destination's own plate solve is the mirror image of the source's. Then the image was mirrored or flipped after the source was solved, by a program that flipped its plate solve with it. Some denoising programs do that when they store the rows of a FITS file in the other order. Such a file already carries a plate solve that fits it, so it needs no copy, and a copy would point the wrong way.

<details>
<summary><b>Technical detail:</b> how the file is written</summary>

A FITS file starts with its header: plain text in lines (cards) of exactly 80 characters, 36 of them to a block of 2880 bytes, the last one `END`, with spaces up to the end of its block. The pixels follow, from the next block on. A card holds a name in its first 8 characters, then `= ` and a value, then, after a `/`, an optional comment.

CopyWcs copies each card whole, all 80 characters, byte for byte. First it removes the destination's plate-solve cards whose names the source lacks. Then a copied card takes the place of the destination's card of the same name, or comes after the destination's last card; the `HISTORY` card comes last. The new header may need more blocks than the old one, so the file cannot be patched where it lies: CopyWcs writes the new header, then copies everything that followed the old header, byte for byte. It writes into a temporary file beside the target, `<target>.copywcs-<8 hex digits>.tmp`, the target's name shortened when the whole would pass the 255 characters a file name may have, which it creates only when no file has that name, and moves that file over the target at the end. A card and the `CONTINUE` cards right under it travel together: they are copied, replaced and removed as one. The destination's `CHECKSUM` card is removed with its old plate-solve cards.

</details>

## Checking the result

CopyWcs reads only the text at the start of the two files. When the processed image carries a plate solve of its own, and the program that mirrored the image flipped that plate solve with it, CopyWcs sees the mirror and refuses the copy. Otherwise a mirrored, flipped or upside-down image still has the same size, and CopyWcs cannot know: the copied plate solve then points the wrong way, and no error is shown. Some programs flip an image without asking, for example when they save the rows of a FITS file in the other order. The window reminds you of it after every copy.

Check each copy once, in Siril:

1. Open the result in Siril.
2. Turn on Siril's annotations, which write the names of the known stars, nebulae and galaxies over the image.
3. Look at an object you know near the middle of the image, and at one near an edge or a corner. A mirrored image can look right in the middle and be wrong towards the edges.

If the names sit on their objects, the copy is right. If they do not:

- The image was probably mirrored or flipped along the way. Mirror it back in the same direction, save it, and copy again; or copy into a version saved before the step that mirrored it.
- Or the destination is not the same image as the source: another night, another crop. Choose the right pair.
- When the processed image still has stars, you can also plate-solve it again in Siril instead.

## When something goes wrong

| What you see | What to do |
| --- | --- |
| **Refused** and `The source and the destination are the same file. Nothing to copy.` | Both boxes name the same file, perhaps written differently: `Stack.fit` and `stack.fit` are one file for Windows. Choose the processed image as the destination. Nothing was written. |
| **Refused** and `The new file '...' is the source itself: writing it would overwrite the plate-solved source. Choose another name for the new file.` | The new file's box names the solved image: writing it would replace your plate-solved stack. Choose another name for the new file. Nothing was written. |
| **Refused** and `The new file '...' is the destination itself. Write into the destination instead, or choose another name for the new file.` | The new file's box names the processed image. To give the plate solve to that file itself, choose **Write into the destination**; to keep it as it is, choose another name for the new file. Nothing was written. |
| **Refused** and `Different dimensions: source (5837, 3867) vs destination (6016, 4016). The WCS would be wrong. Use --force if you know what you are doing.` | The two images are not the same size: the destination was cropped, resized or turned after the plate solve, or it is another image. Choose the right pair, or crop before the plate solve. `--force` is the option **Continue even when the dimensions differ or the image is mirrored**: read [The two options](#the-two-options) before you use it. |
| `WARNING: Different dimensions: ... Continuing anyway (--force).` | **Continue even when the dimensions differ or the image is mirrored** is on and the sizes differ, so the copy was done anyway. Check the result with extra care. |
| **Refused** and `The destination's own plate solve is a mirror image of the source's: the image was mirrored or flipped after the source was solved, so the copied WCS would be wrong. Flip the image back first, or keep its own plate solve. Use --force if you know what you are doing.` | The processed image was mirrored or flipped after the plate solve, and the program that did it flipped the image's own plate solve too. That plate solve already fits the image, so you do not need a copy. If you want the solved image's plate solve anyway, flip the image back first (top to bottom: Siril's **Mirror X**), save it and copy again. Turn on **Continue even when the dimensions differ or the image is mirrored** only if you know that the image's own plate solve is the wrong one. |
| `WARNING: the destination's own plate solve is a mirror image of the source's. Continuing anyway (--force).` | The option is on and the two plate solves face opposite ways, so the copy was done anyway. Check the result with extra care. |
| `WARNING: the source does not look plate-solved (CTYPE1 is missing).` | The source holds no plate solve: you probably chose the image from before the plate solve, or the plate solve was not saved. Plate-solve it in Siril, save it, and copy again. The copy went on with what the source had, such as the details about the camera. |
| **Refused** and `No relevant key found in the source. Nothing to copy.` | The source holds neither a plate solve nor any detail about the camera or the lens. Choose the plate-solved image. |
| **Refused** and `Cannot read the source '...': The file does not begin with SIMPLE - it does not look like FITS.` (or `the destination`) | The file is not a FITS file: a TIFF, for example. Save the image as FITS. |
| **Refused** and `Cannot read the destination '...': Truncated file, or not a valid FITS (the END card is missing).` (or `the source`) | The file is damaged, or was not written to the end. Save it again from the program that made it. |
| **Refused** and `Cannot read the source '...':` with another reason | The reason is Windows' own: another program keeps the file locked, for example, or your account may not read it. |
| **Refused** and `Write error: ...` | The file could not be written: the folder of the new file does not exist, the disk is full, a drive dropped, or the file to replace is read-only or held by another program. The text after `Write error:` is Windows' reason, with your file's name, or with none when Windows gives none (`Access to the path is denied.`, for a read-only file). In a folder where you may change files but not create new ones, it says that access to your file is denied: CopyWcs could not create its temporary file beside it. Nothing was written: the destination, and any file at the new file's name, are as they were, and the temporary file is removed. |
| A file named like `result.fit.copywcs-3f9a0c1e.tmp` beside your file | A copy was cut short: CopyWcs was ended during a copy (Windows logged off or shut down, or the program was killed), or a drive dropped and the file could not be removed. Your file is as it was, or was replaced whole if the copy ended first. Delete the `.tmp` file. |
| **Preview** and **Copy** stay grey | A box does not name a file that exists: check the path. With **Write a new file**, fill in the new file's box. |
| No line under a box | The path does not name a file, or the file is not a FITS image; **Preview** says why. |
| At the start, a message `--lang expects en or ro, got '...'` | The shortcut that starts CopyWcs has a wrong `--lang`, so the window opens in English. Write `--lang ro` or `--lang en` in the shortcut. |
| In Siril, the names fall in the wrong places | See [Checking the result](#checking-the-result). |

**To report a problem**, attach the whole `log` folder: it holds what is needed to see what happened. It sits next to the program, with `CopyWcs.Wpf.log` in it, or in `%LOCALAPPDATA%\CopyWcs\log` when the program's folder cannot be written. It holds five files of 1 MB at most. It holds the paths of your files and the lines copied, which may include the place you observed from (its latitude and longitude), so read it before you send it. It holds no pixel.

<details>
<summary><b>Technical detail:</b> more or less in the log</summary>

The environment variable `COPYWCS_LOG` sets how much the log holds. Set it once for your account from a command window, then start CopyWcs again:

```
setx COPYWCS_LOG trace
```

`trace` adds every card of every header read and written; `debug` is the default; `info`, `warn`, `error` and `fatal` write less and less; `off` writes nothing.

</details>

## Words used in CopyWcs

- **Annotations**: the names of the known stars, nebulae and galaxies that Siril writes over a plate-solved image.
- **Arcsecond (″)**, **arcminute (′)**, **degree (°)**: units of angle on the sky. 60″ make 1′, and 60′ make 1°. The full Moon is about 30′ wide.
- **Card**: one line of the header: 80 characters with a name, a value and, often, a comment, such as `EQUINOX = 2000. / Equatorial equinox`. CopyWcs calls the names **keys**: `Copied 72 keys` means 72 names, a long text's `CONTINUE` cards counted with the card they carry on.
- **Checksum** (`CHECKSUM`, `DATASUM`): a number computed from a file's content, which lets a program check that the file is intact. `CHECKSUM` covers the header and the pixels, `DATASUM` the pixels alone. A copy removes the first, since it changes the header, and keeps the second.
- **CONTINUE**: a card that carries on a text too long for the card above it.
- **Declination (DEC)** and **right ascension (RA)**: the two coordinates of a point on the sky, like the latitude and the longitude on the Earth.
- **Destination**: the processed image that receives the plate solve.
- **Distortion (SIP)**: the way a lens bends the image a little, more towards the edges. The plate solve describes it, so that the positions hold up to the corners.
- **FITS**: the file format of astronomical images, the one Siril uses. Its files end in `.fit`, `.fits` or `.fts`.
- **Header**: the text at the start of a FITS file, before the pixels, one card per line.
- **HISTORY**: a card that notes what was done to the file.
- **Metadata**: data about the image rather than the image itself: the focal length, the date, the camera. The **optical metadata** are the cards about the camera, the lens and the target that CopyWcs can copy with the plate solve.
- **Mirror image** (of a plate solve): a plate solve that describes the sky as seen in a mirror, against another one: the image it belongs to was flipped against the other image.
- **Plate solve**: working out exactly which part of the sky an image shows. Siril does it and writes the answer into the file's header.
- **Siril**: the free astronomy program that stacks and plate-solves the images (<https://siril.org>).
- **Source**: the plate-solved image the cards come from.
- **Stack**: the image Siril makes by lining up and combining the frames of a night.
- **Starless**: an image whose stars were taken out (with StarNet, for example), to work on the nebulae alone. It can no longer be plate-solved.
- **WCS** (World Coordinate System): the cards of a plate solve, which tie each pixel to a point of the sky.

## The console version

CopyWcs also has a console version, `copywcs.exe`. It does the same copy from the command line, with the same choices: a preview (`--dry-run`), a new file (`-o`), the plate solve alone (`--no-optical`), different sizes (`--force`). It is not part of the Astro Darkroom zip, but can be built from the source; its options are in the [CopyWcs README](https://github.com/tcarean/AstroDarkroom/blob/main/WCS_Copy/README.md).
