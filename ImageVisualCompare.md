This page is the user manual of **ImageVisualCompare**, one of the tools of the Astro Darkroom suite. It explains in plain words what the program does, what it needs, and how to use each part of its window.

ImageVisualCompare shows two versions of the same image one over the other, with a vertical line between them that you drag. Left of the line you see version **A**, right of it version **B**. Both always stay at the same zoom and at the same place, so the line sweeps from one version to the other over exactly the same stars.

It is made for the moment when you have processed an image in two ways and want to know which is better, or what a step really changed:

- before and after removing the stars, reducing the noise or sharpening;
- two background extractions, for example GraXpert's and Siril's;
- two stretches, or the version for the screen against the version for print;
- a 16-bit export against an 8-bit one.

Many of these differences are tiny: a gradient of one or two levels in a dark sky, which the eye cannot see on a screen. So ImageVisualCompare also gives you the numbers. For the pixel under the mouse pointer, it shows its red, green and blue in both images at once. And for linear stacks, which look black, it has two of Siril's views, Histogram and False colours, which turn a hidden gradient into something you see at a glance.

ImageVisualCompare only reads your images. It never changes, moves or saves an image. The only thing it writes is its own log (see [When something goes wrong](#when-something-goes-wrong)).

The screenshots show a real image: 32 frames of 2 minutes at ISO 400, taken with a lens of about 20 mm, stacked in Siril 1.4.4. Two pairs are compared: the finished image against its print-preview version, whose dark tones are lifted, and the linear stack against the same stack after GraXpert removed its background gradient.

> **How to read this manual.** The main text needs no special knowledge. Here and there you will find a folded block marked **Technical detail**. Click it to open it: it shows how something works, sometimes with a formula. You can skip every one of them; you do not need them to use ImageVisualCompare. The words the program uses are explained at the end, in [Words used in ImageVisualCompare](#words-used-in-imagevisualcompare). The labels quoted here are the English ones; in Romanian the window says the same things.

## Contents

1. [Before you start](#before-you-start): [what you need](#what-you-need), [starting it](#starting-imagevisualcompare), [the interface language](#the-interface-language)
2. [Comparing two images, in short](#comparing-two-images-in-short)
3. [The two images](#the-two-images): [the same picture](#two-versions-of-the-same-picture), [PNG and TIFF](#png-and-tiff), [FITS](#fits-files), [TIFF with decimal values](#tiff-files-with-decimal-values)
4. [Opening a pair](#opening-a-pair)
5. [The window](#the-window): [the top bar](#the-top-bar), [the comparison area](#the-comparison-area), [the status bar](#the-status-bar)
6. [Moving around](#moving-around)
7. [Reading the pixel values](#reading-the-pixel-values)
8. [Linear stacks: Histogram and False colours](#linear-stacks-histogram-and-false-colours)
9. [Images of different sizes](#images-of-different-sizes)
10. [Changing one image of the pair](#changing-one-image-of-the-pair)
11. [Memory and speed](#memory-and-speed)
12. [When something goes wrong](#when-something-goes-wrong)
13. [What ImageVisualCompare does not do](#what-imagevisualcompare-does-not-do)
14. [Words used in ImageVisualCompare](#words-used-in-imagevisualcompare)

## Before you start

### What you need

- **Windows 10 or 11, 64-bit.**
- **The Astro Darkroom suite.** Download the zip from the [latest release](https://github.com/tcarean/AstroDarkroom/releases/latest), unzip it into any folder and start `AstroDarkroom.exe`. There is nothing to install. The programs are not signed, so the first time you start them Windows SmartScreen may ask whether to run them.
- **Two versions of the same image**, as PNG, TIFF or FITS files (see [The two images](#the-two-images)).

That is all. ImageVisualCompare reads PNG and TIFF with the image reader built into Windows, and FITS with a reader of its own. It needs neither Siril nor the Visual C++ runtime that the suite's tools for camera raw files need.

### Starting ImageVisualCompare

- **From the launcher:** press **Open** on ImageVisualCompare's row in `AstroDarkroom.exe`. It opens in the launcher's language, English or Romanian, and asks for the two images.
- **On its own:** start `ImageVisualCompare.Wpf.exe` from the suite's folder. It speaks English; for Romanian, see [The interface language](#the-interface-language).
- **With the two images:** give it the two files, image A first, and it opens them at once, without asking:

```
ImageVisualCompare.Wpf.exe "D:\Astro\MySessionFolder\result.fit" "D:\Astro\MySessionFolder\result_graxpert.fit"
```

With only one file, or a name that is not an existing file, it starts as usual and asks for the two images. A third file is left out. The two files are used only at the start: later, **Open…** always asks.

You can start ImageVisualCompare more than once, to keep two comparisons open side by side.

> **Tip: ImageVisualCompare in the "Send to" menu.** Press Win+R, type `shell:sendto` and press Enter. In the folder that opens, right-click, choose **New**, **Shortcut**, point it to `ImageVisualCompare.Wpf.exe` (add ` --lang ro` after it for Romanian) and name it ImageVisualCompare. From then on, select two images in File Explorer, right-click them and choose **Send to**, **ImageVisualCompare**: they open as a pair at once. Windows decides which of the two comes first, so look at the top bar to see which one is A.

### The interface language

The window speaks English or Romanian. Opened from the launcher, it takes the launcher's language. Started on its own, it speaks English, unless you add `--lang ro` (or `--lang=ro`) anywhere on the command line:

```
ImageVisualCompare.Wpf.exe --lang ro "D:\Astro\MySessionFolder\result.fit" "D:\Astro\MySessionFolder\result_graxpert.fit"
```

`--lang en` gives English. A language the program does not have (`--lang de`) first shows the message `Unknown language`, then opens the window in English. `--lang` is the program's only option: anything else that starts with a dash and is not a file, such as `-lang ro` with one dash, is named in the message `Unknown option` and left out, and the rest of the line is read as if it were not there. So `-lang=ro A.png B.png` still opens the two images, but `-lang ro A.png B.png` takes `ro` for image A, and the program asks for the two images. Numbers are written the same way in both languages (`5938 × 3888`, `152%`). When a file cannot be read, the reason Windows gives comes in Windows' own language.

## Comparing two images, in short

1. **Start ImageVisualCompare.** A window asks for image A: `Select image A  —  shown left of the divider`. Choose the first version.
2. **Choose image B.** A second window, `Select image B  —  shown right of the divider`, opens in the same folder. Choose the other version.
3. **Wait a few seconds.** The pair appears whole, with the line in the middle: A on the left, B on the right.
4. **Drag the line** left and right, and watch what changes when it passes over a star, a nebula or the dark sky.
5. **Zoom** with the mouse wheel over the place you want to look at closely. Drag the image to move around.
6. **Read the numbers** at the bottom of the window: the colour of the pixel under the pointer, in A and in B.
7. **For linear stacks**, press `H` or `F` to see what is hidden in the dark (see [Linear stacks](#linear-stacks-histogram-and-false-colours)).
8. **To compare A with another version**, press **Change B…** and choose it. A stays, and so does the view.

## The two images

### Two versions of the same picture

ImageVisualCompare lays the two images exactly over each other, pixel on pixel, from their top-left corners. So they must be the same picture: the same framing, the same size, nothing moved. Two versions of one processing are just that, as long as the step between them changed the colours or the brightness and left every star where it was.

If one of them was cropped, resized, rotated or mirrored, the stars no longer line up, and the line shows you two different pictures. When the sizes differ, the program notices and asks first (see [Images of different sizes](#images-of-different-sizes)). A rotation by 180 degrees or a mirror keeps the size, and the program cannot notice it: you see it as stars that jump when the line passes over them.

The two may differ in everything else: a 16-bit PNG against an 8-bit TIFF, a colour image against a black-and-white one, a FITS against a TIFF. Only the width and the height are compared.

### PNG and TIFF

PNG (`.png`) and TIFF (`.tif`, `.tiff`) files open in the forms programs usually write: 8 or 16 bits per colour, in colour or in grey, with or without transparency. TIFF files with decimal values are explained [below](#tiff-files-with-decimal-values).

- **Every image is shown at 8 bits per colour,** the 256 levels a screen shows. The status bar tells you what each file really was, for example `16-bit RGB`, so you always know what you opened. A grey image with transparency reads `8-bit gray + alpha` (or `16-bit`).
- **Siril's "32-bit" PNG is a 16-bit PNG.** A PNG cannot hold more than 16 bits per colour, so that is what Siril writes. The status bar says `16-bit RGB`, and Windows calls it "bit depth 48" (three colours of 16 bits).
- **Other formats.** In the window that chooses a file, under **All files**, you can also pick a JPEG or a BMP: any image Windows itself can read opens, as an 8-bit image. The program is made for PNG, TIFF and FITS.
- **The files are not kept open.** Once a pair is on screen, you can export over one of its files from another program. To see the new version, open it again (see [Changing one image of the pair](#changing-one-image-of-the-pair)).

### FITS files

FITS files (`.fit`, `.fits`, `.fts`) open as image A, as image B or as both, against each other or against a PNG or a TIFF. They may hold whole numbers of 8, 16 or 32 bits, or decimal numbers of 32 or 64 bits, in one plane (shown in grey) or in three (shown in colour). The program knows a FITS by its first bytes, not by its name. It shows the first image the file holds.

- **The values are shown as they are stored, with no stretch.** A processed FITS looks exactly like its 16-bit PNG or TIFF export, level for level, so the two compare fairly. A linear stack, straight from Siril and not yet stretched, looks almost black, as in the screenshot below. That is right: it is what the file holds. To see what is in it, use the two views of [Linear stacks](#linear-stacks-histogram-and-false-colours).
- **The image is the right way up, as Siril shows it.** A FITS stores its rows from the bottom up. ImageVisualCompare shows them the way Siril does, whatever the file says about its row order, so the image is not upside down against Siril.
- **Values from 0 to 1, or from 0 to 65535.** Siril writes decimal values from 0 to 1. Some programs write them from 0 to 65535. ImageVisualCompare notices that, reads such a file on its own scale, and the status bar says so: `32-bit float RGB (0..65535)`.
- **A raw frame shows as a grey mosaic.** A FITS straight from a colour camera, before debayering, opens, but it shows as the grey checkerboard it is: the program does not debayer.
- **Not read:** a compressed FITS (`.fz`), whole numbers of 64 bits, and an image of other than one plane (grey) or three (colour), such as a cube of many planes. A message says which (see [When something goes wrong](#when-something-goes-wrong)).

[[img/ImageVisualCompare/fits-linear.png]]

The linear stack (A, left) against the same stack after GraXpert's background extraction (B, right), both FITS files of 32-bit decimal values. Both look black. At the bottom, the pixel at 4500, 1500 reads `A   0   0   0` and `B   1   1   1`: a difference of one level, which no eye can see.

<details>
<summary><b>Technical detail:</b> how a stored value becomes a level on the screen</summary>

The screen shows 256 levels per colour, from 0 (black) to 255 (full). ImageVisualCompare brings every file to these levels the same way, so a FITS and its 16-bit PNG or TIFF export give exactly the same levels:

```
1.  x = value ÷ full scale           full scale: 255 (8 bits), 65535 (16 bits),
                                      4294967295 (32 bits), 1 (decimal values)
2.  v = round(x × 65535)              a 16-bit value, from 0 to 65535
3.  level = v ÷ 256, rounded down     from 0 to 255: the first 8 of v's 16 bits
```

A 16-bit PNG or TIFF goes through step 3 only, the way Windows itself turns 16 bits into 8. For example the decimal value 0.5 becomes 32768 and shows as level 128; 255 out of 65535 shows as 0, and 256 out of 65535 as 1.

A file of decimal values is read from 0 to 65535, its full scale then being 65535, when more than 1 % of all its values are above 2. A few hot pixels above 2 do not change that. Values below 0, and invalid values (NaN), show black; values above the full scale show white. A FITS's `BZERO` and `BSCALE` are applied before step 1.

</details>

### TIFF files with decimal values

GraXpert and Siril can export a "32-bit" TIFF that holds decimal values, as a FITS does. ImageVisualCompare reads such a TIFF exactly like a FITS of the same values: as stored, with no stretch, from 0 to 1 or from 0 to 65535 by the same rule. The status bar says `32-bit float RGB` (or `gray`, or `RGBA`).

This matters. Windows' own reader takes such values for light and brightens them a lot: on two GraXpert exports, by 73 levels out of 255 on average. A 16-bit stack and its GraXpert result saved as such a TIFF would then look as if one were twice as bright as the other, which the data is not. Only TIFF files of 32-bit decimal values are read this way; a TIFF of 16-bit or 64-bit decimal values is left to Windows, which shows it brighter than stored.

## Opening a pair

At the start, and each time you press **Open…** or `Ctrl+O`, two windows ask for the two files, one after the other:

1. `Select image A  —  shown left of the divider`
2. `Select image B  —  shown right of the divider`, which opens in the folder of image A.

They list the PNG, TIFF and FITS files. In the list of file types at the bottom you can also choose one kind only, or **All files**. At a later **Open…**, the first window opens in the folder of the last image A you chose, also when you then cancelled image B.

- **Cancel** in either window: at the start, the program closes; with a pair on screen, that pair stays as it was.
- **While the pair loads**, a dark veil covers the window and says what is happening: `Opening…`, then `Decoding <file name>…` for each file, then `Almost there…`. The two files are read one after the other, in a few seconds.
- **The pair appears whole**, with the line in the middle. The pair that was on screen stays there until the new one is ready.
- **While a pair is opening**, **Open…**, `Ctrl+O`, **Change A…**, **Change B…** and **About** do nothing, so that two pairs never load at the same time. **Help** and `F1` still open this manual.

When the two images do not have the same size, a question comes first (see [Images of different sizes](#images-of-different-sizes)). When a file cannot be read, a message says why, and the two windows ask again (see [When something goes wrong](#when-something-goes-wrong)).

## The window

The window starts maximised. It can be made no narrower than 1180 pixels (on a screen at 100 %), so both **Change** buttons and every button of the top bar always stay whole, in both languages; on a 1920-pixel screen it therefore does not snap to half of the screen. From top to bottom: the top bar, the comparison area with the two images, and the status bar. The screenshots show the window without its title bar, which names the pair and the program: `de_printat.png  vs  de_printat_PRINT_preview_16bit.tif  —  Image Visual Compare 1.1.1`.

[[img/ImageVisualCompare/main.png]]

The finished image (A, left, `de_printat.png`, a 16-bit PNG) against its print-preview version (B, right, a 16-bit TIFF), shown whole at 24 %. The dark tones of B are lifted, so its sky is lighter. The numbers at the bottom are those of a point of dark sky, at 4500, 1500: A reads `22 24 25`, B `44 47 47`.

Everything is dark, whatever the Windows theme: a bright frame around an astrophoto makes you misjudge how dark its sky really is. Only the windows that choose the files follow the Windows theme.

### The top bar

[[img/ImageVisualCompare/toolbar-pair.png]]

On the left, the pair: the name of image A, the **Change A…** button, `vs`, the name of image B and the **Change B…** button. Each of the two buttons changes that image alone and keeps the other (see [Changing one image of the pair](#changing-one-image-of-the-pair)); they are grey until a pair is on screen. A long name takes all the room up to the buttons on the right; only then is it cut short with `…`.

[[img/ImageVisualCompare/toolbar-tools.png]]

On the right, after the word **Navigation**:

| Button | What it does | Key |
| --- | --- | --- |
| **−** and **+** | zoom out or in by one step, around the middle of the view; between them, the zoom in percent | `-` and `+` |
| **Fit** | shows the whole image | `Ctrl+0` |
| **100%** | puts one pixel of the image on one pixel of the screen | `Ctrl+1` |
| **Histogram** | the Histogram view, for linear stacks; press it again to go back | `H` |
| **False colours** | the False colours view, for linear stacks; press it again to go back | `F` |
| **Open…** | asks for a new pair, both images | `Ctrl+O` |
| **Help** | opens this manual in your browser, at the section about what is on screen | `F1` |
| **About** | shows the version, the licence and the part written by others | |

The three keys with `Ctrl` work with `Ctrl` alone: `Ctrl+Shift+0`, or `AltGr+O`, which Windows takes for `Ctrl` and `Alt`, does nothing.

**Histogram** and **False colours** are grey when the pair cannot use them, as in the first screenshot (see [Linear stacks](#linear-stacks-histogram-and-false-colours)). The view in use is lit, as in the [Histogram](#histogram) screenshot.

**Help**, with its question mark in a turquoise circle, opens this manual in your browser at the section about what you are looking at: [The window](#the-window) in the normal view, [Histogram](#histogram) or [False colours](#false-colours) in those views, and [Opening a pair](#opening-a-pair) while the dark veil of a load covers the window. `F1` does the same wherever you are in the window; held down, it opens the manual once. The manual is in English, also when the window speaks Romanian.

**About** shows the program's version, its licence (ImageVisualCompare is free software, under the GNU GPL version 3), and the one part written by others that it uses: NLog, which writes the log. **Close**, `Enter` or `Esc` closes it.

### The comparison area

- **The line** (called "the divider" in the file windows) is the turquoise vertical line: image A shows left of it, image B right of it. Drag it anywhere along its height, or by its handle, the small rounded box in the middle.
- **The badge** at the top right repeats the zoom.
- **The minimap**, at the bottom left, shows the whole image small, with a rectangle around the part on screen, as in the [400 % screenshot](#moving-around). Click or drag in it to jump to another place. The rectangle disappears when the whole image is on screen. The minimap is drawn from image A.
- **`M`** hides the badge and the minimap, and `M` again shows them. From 100 % up the image stops at the edges of the window, so its bottom-left corner lies under the minimap and its top-right corner under the badge; with both hidden you can see what is there. They stay hidden for the next pair too, until you press `M` again or start the program again. The zoom still shows in the top bar. Held down, the key acts once.
- **Scroll bars** appear when the image is larger than the view, on that side only. They float over the image and take no room from it.
- **Around the image**, when it does not fill the window, the background is dark grey. Black is the background the two images are drawn on: it shows only where an image does not reach (see [Images of different sizes](#images-of-different-sizes)).

### The status bar

[[img/ImageVisualCompare/status-bar.png]]

From left to right:

- **The pair:** its size in pixels, then what each file really is: `5938 × 3888  ·  A 16-bit RGB  ·  B 16-bit RGB`. In the Histogram or False colours view, the view's name is added at the end: `  ·  Histogram`. For two images of different sizes, see [Images of different sizes](#images-of-different-sizes).
- **The pixel under the pointer:** where it is (`2790, 3086`: the column, then the row, counted from the top-left corner of the image, starting at 0), then its red, green and blue in A (`A  50  34  31`) and in B (`B  79  60  57`). When the pointer is off the image, these three are empty. See [Reading the pixel values](#reading-the-pixel-values).
- **The memory** the program uses: `managed 5 MB, process 365 MB`, read again every 2 seconds (see [Memory and speed](#memory-and-speed)).
- **A reminder of the controls:** `wheel to zoom · drag the line to move it · drag to pan · ←/→ nudge · Ctrl+O open · H histogram · F false colours · M minimap · F1 help`, cut short when the window is narrow.
- **On the right**, always: the program's name, its version and the copyright.

When the window is too narrow for the whole bar, the reminder gives up its room first, then the memory, then the pair, each cut short with `…`. The pixel's position and its two values stay whole.

## Moving around

| To... | Do this |
| --- | --- |
| move the line | drag it, anywhere along its height, or by its handle |
| move the line by one pixel | `←` or `→`; with `Shift`, by 10 |
| move the image | drag it anywhere away from the line, or use the scroll bars |
| zoom in or out at a place | turn the mouse wheel over that place (15 % a notch); `Ctrl` + wheel does the same |
| move the image sideways | `Shift` + wheel |
| zoom by steps | `+` and `-`, on the main keyboard or on the number pad, or the **+** and **−** buttons |
| see the whole image | `Ctrl+0`, or **Fit** |
| see the real pixels | `Ctrl+1`, or **100%** |
| jump to another place | click or drag in the minimap |
| see the corner under the minimap | `M` hides the minimap and the badge; `M` again shows them |

- **The line stays where you put it.** It belongs to the window, not to the images: zooming and moving slide both images under it, together. When you resize the window, the line keeps its share of the width. A new pair puts it back in the middle.
- **The zoom goes from the whole image up to 1600 %.** Below that you would only get a small picture lost in an empty window, so the zoom stops when the whole image is on screen. The exception is an image smaller than the window: it is shown enlarged to fill the window, and it can go down to 100 %, its own size.
- **100 % puts one pixel of the image on one pixel of the screen**, also on a screen that Windows enlarges to 125 % or 150 %. For looking at single pixels, that is the honest view.
- **From 400 % up, the pixels show as small squares**, as they really are, instead of being smoothed into each other.
- **The keys work when the image area has the keyboard focus.** It gets it when a pair opens, when you click in it, and again right after you click a button of the top bar. `Ctrl+O`, `H`, `F`, `M` and `F1` work wherever the focus is.

[[img/ImageVisualCompare/zoom.png]]

The same pair at 400 %, on a small pink nebula in the lower middle of the image. The minimap, at the bottom left, frames the part on screen, and the scroll bars have appeared on the right and at the bottom. The pixel read is in the dark area above and to the left of the nebula, at 2790, 3086: A `50 34 31`, B `79 60 57`. Click the screenshot to see it at full size, where each pixel of the image is a square of 4 × 4 screen pixels.

<details>
<summary><b>Technical detail:</b> the zoom steps, and screens that Windows enlarges</summary>

The steps of **+** and **−** are 2, 3, 5, 8, 12.5, 17, 25, 33, 50, 67, 100, 150, 200, 300, 400, 600, 800, 1200 and 1600 %. A zoom between two steps goes to the next one. The wheel multiplies or divides the zoom by 1.15 for each notch, keeping the point under the pointer in place: three notches from 100 % give 152 % (1.15 × 1.15 × 1.15 = 1.52). With `Shift`, a notch moves the view sideways by 140 screen pixels.

Windows can enlarge everything on a screen, to 125 % or 150 % for example. ImageVisualCompare counts its zoom in the screen's real pixels, so 100 % stays one image pixel per screen pixel on every monitor, also when two monitors are enlarged differently. The line, on the other hand, moves in Windows' enlarged units: at 150 %, `→` moves it by 1.5 screen pixels, and `Shift+→` by 15.

Below 400 %, the images are smoothed as they are drawn. From 400 % up, each pixel of the image is drawn as a square of the screen's pixels (nearest neighbour): 4 × 4 at 400 %, 8 × 8 at 800 %.

</details>

## Reading the pixel values

The numbers in the status bar are often the only way to see a difference. On a dark sky, a difference of one or two levels out of 255 is invisible to the eye, and plain in the numbers.

- **They are the levels on the screen**, from 0 (black) to 255 (full), for red, green and blue, read from both images at the same pixel. Move the pointer, and they follow it.
- **A 16-bit file is shown, and read, at 8 bits.** Its 65536 levels are grouped by 256 into the screen's 256. So two 16-bit files that differ by less than 256 out of 65536 may read the same.
- **For a FITS or a TIFF of decimal values,** the numbers are the levels on the screen too, not the decimal values stored in the file.
- **`—`** in place of the numbers means that the pointer is on a part of the canvas this image does not reach. The black there is not part of the picture (see [Images of different sizes](#images-of-different-sizes)).
- **In the Histogram view,** the numbers are the levels after the view has spread them, not the file's. Press `H` again to read the file's.
- **In the False colours view,** each image gets one number: the level its colour stands for, for example `A  49` and `B  41`, not the colour's red, green and blue.

## Linear stacks: Histogram and False colours

A linear stack is the image Siril makes before any stretch. Almost everything in it sits in the very darkest levels, so on screen it looks black. Any defect in it looks black too: a gradient from light pollution, the shadow of a dust speck, a band, a patch where the background extraction went wrong. Siril shows such an image through its display modes; ImageVisualCompare has two of them, the same as Siril's:

- **Histogram** (`H`) spreads the dark levels over the whole range of the screen, as Siril's **Histogram** display mode does.
- **False colours** (`F`) spreads them the same way, then paints each level in a colour of the rainbow, as Siril's false colours do.

They work when **both files are FITS, or TIFF files of decimal values**: the files shown as stored. When the pair holds a PNG, or a TIFF of whole numbers, the two buttons are grey and the two keys do nothing.

- Press the same button or key again to go back to the normal view.
- A switch reads both files again, in the new view: a second or two for a 23-megapixel stack. The zoom, the place and the line stay where they were.
- Holding the key down switches only once.
- The view stays on for the next pair you open, when that pair can use it; otherwise the next pair opens in the normal view.

### Histogram

[[img/ImageVisualCompare/histogram.png]]

The same two linear stacks as above, in the Histogram view. Left, before GraXpert: the sky grows brighter towards the bottom of the frame. Right, after GraXpert: the background is even, and the dark dust lanes of the Milky Way stand out. In the normal view, both were black.

How it works, in plain words: the program sorts all the pixels of an image from the darkest to the brightest, and gives each of the screen's 256 levels the same number of pixels. A tiny step in the data, which fitted inside one level of the screen, now covers many. So the faintest gradient becomes plain.

What it cannot tell you is **how much**. A difference of 0.5 % and one of 10 %, if they have the same shape, look the same. Use the Histogram view to see **where** something is, and the [numbers](#reading-the-pixel-values) or the normal view to judge how strong it is. Also keep in mind:

- **Each image is spread on its own.** The same value can look brighter in A than in B. Compare shapes, not brightness.
- **Each colour is spread on its own,** so the colours of the view are not the colours of the image.

### False colours

[[img/ImageVisualCompare/false-colours.png]]

The same pair in False colours. Each level has its own colour: magenta for the darkest, then blue, cyan, green and yellow, up to red for the brightest. In A (left) the colours run from blue at the top to orange and red at the bottom: that is the gradient. In B (right) the sky keeps much the same colour from top to bottom, and the Milky Way stands out from it.

The colours are worked out on one layer: for a colour image, the average of its red, green and blue. So a colour says how bright a place is, not what colour it is. Under the pointer, the status bar gives the level each colour stands for: here `A  49` and `B  41`.

<details>
<summary><b>Technical detail:</b> the two views, exactly</summary>

Both follow Siril 1.4.4. **Histogram** is a histogram equalisation. For each colour of each image, the 16-bit values (from 0 to 65535, as in step 2 of the detail on [FITS files](#fits-files)) are counted in 65536 bins. The pure black of bin 0 is left out of the counts, but counted among the pixels. A value v then shows as

```
level(0) = 0
level(v) = round( 255 × (pixels with a value from 1 to v) ÷ (all the pixels) )
```

So a plane of four pixels with the values 1, 2, 2 and 3 shows the levels 64, 191, 191 and 255; with six more pixels at 0, it shows 26, 77, 77 and 102, and 0 for the six. A grey image is spread once and shown on the three colours.

**False colours** spreads one layer that way: the plane of a grey image or, for a colour image, the average of its three 16-bit values, (r + g + b) ÷ 3, rounded. Each level then shows as the fully saturated colour of hue `300° − level × 300° ÷ 255`:

| Level | 0 | 51 | 102 | 153 | 204 | 255 |
| --- | --- | --- | --- | --- | --- | --- |
| Colour | magenta | blue | cyan | green | yellow | red |
| Red, green, blue | 255 0 255 | 0 0 255 | 0 255 255 | 0 255 0 | 255 255 0 | 255 0 0 |

</details>

## Images of different sizes

When the two images do not have the same width and height, ImageVisualCompare asks before it reads them. The window `Images have different sizes` gives both sizes, and the size they would be compared on:

[[img/ImageVisualCompare/padding-question.png]]

- **Yes:** the two are compared on a canvas as wide as the wider one and as tall as the taller one, both placed at its top-left corner. Where an image does not reach, black shows: right of the narrower one, below the shorter one.
- **No**, `Esc` or closing the question: nothing is read, and the windows that choose the files ask again. After **Change A…** or **Change B…**, the pair on screen stays instead.

Your files are not changed, and no image is copied into a larger one: the black is the background both images are drawn on anyway.

[[img/ImageVisualCompare/padded.png]]

The finished image (A, 5938 × 3888) against the same image cropped to the shape of a 50 × 35 print and saved as an 8-bit TIFF (B, 5554 × 3888). B ends 384 pixels before the right edge of the canvas, and black fills the rest. The status bar names the canvas and both sizes: `5938 × 3888 padded  ·  A 5938 × 3888  ·  B 5554 × 3888  ·  A 16-bit RGB  ·  B 8-bit RGB`. The pixel read is in that black band, at 5700, 1900: A reads `23 25 25`, and B `—`, so the black band is never taken for a black part of the picture.

## Changing one image of the pair

To compare one reference with several versions, you do not need to choose the reference again each time:

- **Change A…**, after the name of image A in the top bar, asks for a new image A and keeps B;
- **Change B…**, after the name of image B, asks for a new image B and keeps A.

The window that asks opens in the folder of the image it replaces. Only the new file is read; the other image stays as it was. When the new image has the same size as the one it replaces, the zoom, the place and the line stay exactly where they were, so you look at the same stars in the next version. When its size differs from the kept image's, the [size question](#images-of-different-sizes) comes first, and a pair whose canvas changed size is shown whole, as a new pair is. **Cancel**, **No**, or a file that cannot be read, leave the pair on screen as it was.

If the Histogram or False colours view is on and the new image cannot use it (a PNG, for example), the pair goes back to the normal view.

**Open…** and `Ctrl+O` still replace both images.

> **Tip: after a new export.** ImageVisualCompare does not keep the files open. You can export over B from Siril or GraXpert while the pair is on screen, then press **Change B…** and choose the same file again: the new version takes its place, at the same zoom and the same place.

## Memory and speed

- **An image takes 4 bytes per pixel** once it is read, whatever its size on disk: about 92 MB for an image of 5938 × 3888 pixels (23 megapixels), about 185 MB for the pair.
- **On screen**, the program holds about 300 to 600 MB in all, depending on the zoom levels you visited. That is a ceiling it reaches and stays at, not a leak.
- **While a new pair loads,** the old one stays on screen, so for a few seconds both are in memory. Then the old one is let go. When an open, a change or a switch of view fails after one image was already read, that image's memory is given back once you close the message.
- **Opening** two 16-bit files of 100 to 130 MB takes a few seconds. A switch of view reads both files again, in a second or two.

In the status bar, `managed` is the small part of the memory that .NET, the framework the program is written in, manages itself, and `process` all the memory the program holds, in megabytes.

## When something goes wrong

| What you see | What to do |
| --- | --- |
| `Cannot compare these files`, with `Could not read <file name>.` and a reason on the next line | The file is missing, locked by another program, damaged, or in a format Windows cannot read. The reason on the second line is Windows' own. Then the windows that choose the files ask again; after **Change A…** or **Change B…**, the pair on screen stays. |
| `Could not read <file name>.` and `No imaging component suitable to complete this operation was found.` | The file is not an image Windows can read, whatever its name says. |
| `Could not read <file name>.` and `An image of 40000 × 30000 is too large to show.` | The image is too large for the program. The numbers are the size its file gives. |
| `The file has changed on disk: it was 5938 × 3888, it is now 4000 × 3000. Open the pair again.` | The file was saved again at another size while it was being opened, or while its pair was on screen and had to be read again, at a switch of view. The pair on screen stays as it was. Open the pair again. |
| `FITS: a tile-compressed image is not read.` | A compressed FITS (`.fz`). Save it uncompressed, from Siril for example. |
| `FITS: BITPIX 64 is not read.` | A FITS of 64-bit whole numbers. Save it with 32-bit decimal values, or with 16 bits. |
| `FITS: an image with 4 planes is not read; 1 or 3 are.`, or `FITS: an image with 4 axes is not read; 2, or 3 with 1 or 3 planes, are.` | The file holds a stack of planes, not one image. |
| `FITS: no image found in the file.` | The file holds only tables, no image. |
| `FITS: the header is not valid.`, `FITS: the header ends before its END card.`, or `FITS: the file ends before the image data does.` | The file is damaged, or was not written to the end. Save it again from the program that made it. |
| `FITS: an image of <width> × <height> is too large to show.` | The image is too large for the program. |
| The image is black | A linear stack: that is what the file holds. Press `H` or `F` (see [Linear stacks](#linear-stacks-histogram-and-false-colours)). |
| **Histogram** and **False colours** stay grey | One of the two files is a PNG, or a TIFF of whole numbers. The two views need two FITS files, or TIFF files of decimal values. |
| The keys do nothing | Click once in the image: the keys work when the image area has the keyboard focus. |
| **Open…** does nothing | A pair is still opening. Wait until it is on screen. |
| The stars jump when the line passes over them | The two are not the same framing: one of them was cropped, resized, rotated or mirrored (see [Two versions of the same picture](#two-versions-of-the-same-picture)). |
| A FITS looks upside down against another program | ImageVisualCompare shows a FITS the way Siril does. A program that reads the rows the other way shows it upside down. |
| A TIFF of decimal values looks darker here than in another viewer | Another viewer may brighten it; ImageVisualCompare shows the values as stored (see [TIFF files with decimal values](#tiff-files-with-decimal-values)). |
| At the start, `Unknown language` | The shortcut that starts the program has a wrong `--lang`, so the window opens in English. Write `--lang ro` or `--lang en` in the shortcut. |
| At the start, `Unknown option` | The shortcut or the command line has something that starts with a dash and is not `--lang`, for example `-lang ro` with one dash. It is left out; write `--lang ro`, with two dashes. |

**To report a problem**, attach the whole `log` folder: it holds what is needed to see what happened. It sits next to the program, with `ImageVisualCompare.Wpf.log` in it, or in `%LOCALAPPDATA%\ImageVisualCompare\log` when the program's folder cannot be written. It holds five files of 1 MB at most. In the suite's folder, the other tools that keep a log keep it in the same folder, under their own names. The log holds the paths of your files and what the program found in them, never their pixels.

<details>
<summary><b>Technical detail:</b> more or less in the log</summary>

The environment variable `IMAGEVISUALCOMPARE_LOG` sets how much the log holds. Set it once for your account from a command window, then start ImageVisualCompare again (close the Astro Darkroom launcher first, if you start the program from it):

```
setx IMAGEVISUALCOMPARE_LOG trace
```

`trace` adds every line of the FITS headers, also those of a file the program refuses; `debug` is the default; `info`, `warn`, `error` and `fatal` write less and less; `off` writes nothing. At `trace`, the FITS lines can include the observer's name and the coordinates of the site, as Siril writes them: read the log before you attach it to a public report. `setx IMAGEVISUALCOMPARE_LOG debug` goes back to the default.

</details>

## What ImageVisualCompare does not do

- It does not compute a difference image (A minus B, enlarged).
- It has no key that swaps A and B over the whole view: drag the line instead.
- It does not take files dropped on its window: use **Open…**, the command line or the **Send to** menu.
- It remembers nothing from one start to the next: neither the last pair nor the language. The Astro Darkroom launcher remembers its own language and passes it on.
- It does not debayer, stretch, save or change any image.

## Words used in ImageVisualCompare

- **8-bit, 16-bit, 32-bit float**: how finely a file stores each colour of a pixel: in 256 steps, in 65536 steps, or as a decimal number. The screen shows 256 steps.
- **Background extraction**: removing the gradient of the sky's glow from an image, with GraXpert or Siril for example.
- **Canvas**: the area the two images are compared on. It is larger than one of them when their sizes differ.
- **Debayering**: turning the raw mosaic of a colour camera into a colour image.
- **False colours**: showing the levels of brightness as the colours of a rainbow, so that small steps of brightness become changes of colour.
- **FITS**: the image format of astronomy, the one Siril uses. Its files end in `.fit`, `.fits` or `.fts`.
- **Fit**: the zoom at which the whole image fills the view.
- **Float** (decimal value): a number with decimals, such as 0.0137, which FITS files and some TIFF files store. Most PNG and TIFF files store whole numbers.
- **Gradient**: a slow change of brightness across the sky, from light pollution or the Moon, for example.
- **GraXpert**: a free program that removes gradients and noise from astronomical images.
- **Histogram**: the count of how many pixels have each brightness. **Histogram equalisation**, the Histogram view, spreads the brightness so that each level of the screen gets the same number of pixels.
- **Level**: one of the 256 steps of brightness a screen shows for each colour, from 0 (black) to 255 (full).
- **Line** (the divider): the vertical line between image A, on its left, and image B, on its right.
- **Linear**: an image whose values still follow the light collected, before any stretch. It looks almost black.
- **Minimap**: the small picture of the whole image, at the bottom left of the window.
- **Padding**: the black that shows around the smaller image when the two sizes differ. It exists only on screen, never in your files.
- **Pixel**: one dot of the image.
- **RGB**: red, green and blue, the three colours every pixel is made of.
- **Siril**: the free astronomy program that stacks and processes images (<https://siril.org>).
- **Stack**: the image made by combining the frames of a night.
- **Stretch**: brightening the dark levels of a linear image, so that what is in it shows.
