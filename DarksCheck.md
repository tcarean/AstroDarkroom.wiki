This page is the user manual of **DarksCheck**, one of the tools of the Astro Darkroom suite. It explains in plain words what the program does, what it needs, and what each of its tabs shows.

A **dark** is a photo taken with the lens covered, with the same exposure and ISO as the photos of the night, the **lights**. No light reaches the sensor, so a dark holds only what the sensor adds by itself: a faint glow from its own warmth, the **hot pixels** (single pixels much brighter than the rest, always in the same place) and faint marks that sit in the same place in every frame. Siril stacks your darks into a **master dark** and subtracts it from every light, which takes all of that out. This works well only when the darks match the lights: the same exposure, the same ISO, and the sensor as warm as it was during the lights, because a warmer sensor has brighter hot pixels.

DarksCheck checks the darks of a camera, laid out the way Siril lays them out, or a folder of darks you keep for other nights, a **library**. It answers the questions you have before you trust them:

- Do my darks fit my lights? Can Siril subtract them as they are?
- Did light get into the camera while I took them?
- Did the camera warm up or cool down during the series, and which frames should I leave out?
- Is any frame noisier than the others? Are there dead pixels?
- Did I take enough darks?
- How warm was the sensor, as one number I can write on the folder, so that I can pick darks from a library for another night?

DarksCheck only reads your files. It never changes, moves, renames or deletes a frame, and it never writes anything into the folder you open. It proposes a name for the folder, but you rename it yourself.

The screenshots show a real night: 82 lights of 2 minutes at ISO 1600, with 35 darks and 30 biases. DarksCheck's limits come from tests with one camera. Raw files from other cameras are read too.

> **In short.** Start DarksCheck and choose the folder of the night, the one that holds `darks\` (and, if you have them, `biases\` and `lights\`). Wait a minute or two while it reads every frame. Then read the **Summary** tab from the top: each check ends with a coloured word, green when all is well. The second card answers the main question: can Siril subtract your darks from your lights as they are?

> **How to read this manual.** The main text needs no special knowledge. Here and there you will find a folded block marked **Technical detail**. Click it to open it: it shows how a figure is worked out, sometimes with a formula. You can skip every one of them; you do not need them to use DarksCheck. The words the program uses are explained at the end, in [Words used in DarksCheck](#words-used-in-darkscheck). The labels quoted here are the English ones; in Romanian the window says the same things.

## Contents

1. [Before you start](#before-you-start)
2. [The folder you open](#the-folder-you-open)
3. [Opening a folder](#opening-a-folder)
4. [The top bar](#the-top-bar)
5. [Reading the figures](#reading-the-figures)
6. [The tabs](#the-tabs): [Summary](#summary), [Frames](#frames), [Maps](#maps), [Hot pixels](#hot-pixels), [Match with lights](#match-with-lights), [Index](#index), [ADU scale explained](#adu-scale-explained), [Report](#report)
7. [Darks from another folder](#darks-from-another-folder)
8. [The files DarksCheck writes](#the-files-darkscheck-writes)
9. [When something goes wrong](#when-something-goes-wrong)
10. [Words used in DarksCheck](#words-used-in-darkscheck)
11. [The console version](#the-console-version)

## Before you start

### What you need

- **Windows 10 or 11, 64-bit.**
- **The Astro Darkroom suite.** Download the zip from the [latest release](https://github.com/tcarean/AstroDarkroom/releases/latest), unzip it into any folder and start `AstroDarkroom.exe`. There is nothing to install. The programs are not signed, so the first time you start them Windows SmartScreen may ask whether to run them.
- **Microsoft's Visual C++ runtime (x64)**, to read camera raw files (NEF, CR2, ARW and the others). Most computers already have it. If yours does not, the Astro Darkroom launcher says so and gives Microsoft's download link: <https://aka.ms/vc14/vc_redist.x64.exe>. FITS files are read without it.
- **Enough memory.** DarksCheck keeps the darks and the biases in memory while it works, about 48 MB a frame for a 24-megapixel camera. A night of 20 darks, 30 biases and 32 lights takes up to 6 GB.
- **Your darks**: the folder of one night, laid out the way Siril lays it out, or a folder of darks (see [The folder you open](#the-folder-you-open)). You do not need Siril to run DarksCheck.

### Starting DarksCheck

- **From the launcher:** press **Open** on DarksCheck's row in `AstroDarkroom.exe`. DarksCheck opens in the launcher's language, English or Romanian.
- **On its own:** start `DarksCheck.Wpf.exe` from the suite's folder. It speaks English. For Romanian, start it with `--lang ro`, for example from a shortcut whose target ends in `DarksCheck.Wpf.exe --lang ro`. You can also give it the folder, and it opens that folder right away:

```
DarksCheck.Wpf.exe "D:\Astro\MySessionFolder" --lang ro
```

The window opens maximised.

## The folder you open

DarksCheck opens one of two kinds of folder: the folder of one night, or a folder of darks you keep for other nights.

### The folder of a night

The working folder of one night, laid out the way Siril and its scripts lay it out:

```
MySessionFolder\
    darks\       DSC_0083.NEF ... DSC_0117.NEF   <- required
    biases\      DSC_0118.NEF ... DSC_0147.NEF   <- optional, recommended
    lights\      DSC_0001.NEF ... DSC_0082.NEF   <- optional, recommended
    flats\       ...                             <- not used
    process\     ...                             <- not used
```

| What | Needed? | What DarksCheck does with it |
| --- | --- | --- |
| `darks\` | yes | The frames it checks. Every check reads them. |
| `biases\` | no, but recommended | Frames with the shortest exposure and the lens covered. With them DarksCheck can tell light that got into the camera from a quirk of how the sensor is read, and it measures the noise the sensor adds to every frame. Without them, some lines say they cannot be measured. |
| `lights\` | no, but recommended | The photos of the night. With them DarksCheck answers the main question: do the darks fit the lights? It reads every light, one at a time. |
| `flats\`, `process\` and the rest | no | Never opened. |

### A library of darks

A **library** is a folder of darks you keep to use on other nights: taken at home, or at the end of another night, at a temperature you know. The darks sit right in the folder, or in a `darks\` folder inside it:

```
MyDarkLibrary\
    DSC_0001.NEF ... DSC_0030.NEF               <- the darks, right in the folder ...

MyDarkLibrary\
    darks\       DSC_0001.NEF ... DSC_0030.NEF  <- ... or in its darks\
```

When the darks sit right in the folder, DarksCheck looks for nothing else in it. A library is checked like the darks of a night, but without lights there is nothing to compare it with; [Darks from another folder](#darks-from-another-folder) says how to compare it with a night.

### A few rules

- **The frames** are camera raw files (`.nef`, `.cr2`, `.cr3`, `.arw`, `.dng`, `.raf`, `.pef`) or FITS files (`.fit`, `.fits`, `.fts`). When a folder holds raw files, only those are read; otherwise its FITS files. The two kinds are never mixed.
- The frames are taken **in the order of their file names**: frame 1 is the first file. The [Frames](#frames) tab numbers them so.
- **All the darks must be alike**: the same size, the same ISO and the same exposure as the first one (within 2 %). A dark that is not is left out of every figure and listed on the Frames tab with the reason.
- An empty `darks\` is an error. DarksCheck does not then use the frames at the top of the folder, because that is where Siril puts the stacked results.
- A folder with `lights\` but no `darks\` (you took no darks that night) needs darks from another folder: see [A night without darks](#a-night-without-darks).
- **Above 60 darks** (or 60 biases), DarksCheck reads only some of them, evenly spaced, to save memory, and lists the others as `skipped`. **MAX FRAMES** in the top bar changes the 60. The lights are always all read.
- A FITS file does not say where the camera's black level is, so for FITS frames DarksCheck takes it from the first bias, or from the first dark when there are no biases. The `=== DARKS` line at the top of the Summary says which.

> **Tip: darks that fit.** Take the darks with the same exposure and ISO as the lights, with the lens cap on and the viewfinder covered, one right after the other, and with the camera where it took the lights, so that the sensor is as warm as it was then. Take at least 10. Add biases too: the shortest exposure, at the same ISO, with the lens covered. DarksCheck checks each of these.

## Opening a folder

1. **Start DarksCheck.** A window asks you for a folder right away: "Choose the Siril session folder (the one with darks\\) or the folder of darks".
2. **Choose the folder**: the folder of the night, the one that holds `darks\`, or your library.
3. **Wait.** The analysis starts by itself. A dark screen over the window says how far it got: first "Opening the session...", then "Reading the biases", "Reading the darks", "Measuring the darks" and "Measuring the lights", each with how far it got, such as "Reading the darks: 20 / 35". A bar shows the progress.
4. **Read the results.** When the analysis ends, eight tabs appear: Summary, Frames, Maps, Hot pixels, Match with lights, Index, ADU scale explained and Report. Start with **Summary**.

How long it takes: on the test computer (8 cores, reading 4 frames at a time), a night of 20 darks, 30 biases and 32 lights of 24 megapixels takes about a minute, and a library of 30 darks under half a minute. Every light is read, so a long night takes longer.

Good to know:

- **Stop**, on the wait screen and in the top bar, stops the analysis. Nothing is kept, and a line under the top bar says "The analysis was stopped."
- If you close the folder window without choosing, DarksCheck shows "Choose the folder of a session or of a library of darks" and a **Choose folder...** button.
- If the folder cannot be used, a red card says "The folder cannot be analysed", gives the reason, and offers **Choose another folder...** and **Choose partner...** (see [When something goes wrong](#when-something-goes-wrong) and [A night without darks](#a-night-without-darks)).
- A frame that cannot be read does not stop the analysis. The other frames are measured, and that frame is listed with its error: a dark on the [Frames](#frames) tab, a light in the lights table of [Match with lights](#match-with-lights), a bias in a `WARNING` line of the Summary's first card.
- **Choose folder...** in the top bar opens another folder. The result of the first one is dropped, and so are the partner and the lights you chose for it.
- The settings of the top bar are read when a folder is opened, and when choosing a partner or other lights runs it again. To use a changed setting, open the same folder again.

## The top bar

The top bar is the same on every tab; you can see it at the top of every screenshot below.

- **On the left**: the program's name and version, and the copyright. Under **SIRIL SESSION FOLDER OR LIBRARY OF DARKS**, the folder you opened.
- **In the middle**: four settings. Leave them as they are unless you need to change them. Hover over any of them for a short explanation. DarksCheck remembers them for the next start.
  - **THREADS**: how many frames are read at the same time. Blank, or anything that is not a whole number, means half of your computer's cores. More is faster, but takes more memory.
  - **MAX FRAMES**: how many darks (and how many biases) are held in memory, 48 MB each for a 24-megapixel camera. When there are more, only some are read, evenly spaced: one in two, for example. 60 by default. The lights are all read, whatever it says. Check 9 then counts the darks read, not the darks in the folder, and its verdict does not say how many could be left out.
  - **SIGNAL / ISO STOP**: how many times the signal grows at each ISO stop, from ISO 400 to 800 for example. DarksCheck uses it to bring every frame to ISO 400, so that frames taken at different settings can be compared. 2, the default, means it doubles at each stop, as on the test camera.
  - **DEGREES / DOUBLING**: by how many degrees the sensor must warm for what it gathers from its own heat to double. DarksCheck turns every "warmer" or "colder" into degrees with it. 6 by default, the test camera's.
  - In the last three, a value that is not a positive number written with a dot (`1.8`, not `1,8`) gets a red border, and the default is used.
- **On the right**: the buttons.
  - **Choose folder...** opens another folder.
  - **Stop** appears while an analysis runs.
  - **Write the files...** saves the report, the figures of every frame and the maps into a folder you choose (see [The files DarksCheck writes](#the-files-darkscheck-writes)). It works once an analysis has finished.
  - **Help**, or the F1 key, opens this manual in your browser, at the section of the tab you are on. Before a folder is opened, and while one is read, it opens [Opening a folder](#opening-a-folder); on the red card of a folder that cannot be analysed, [When something goes wrong](#when-something-goes-wrong).
  - **About** shows the version, the licence and the parts DarksCheck uses from others.

## Reading the figures

Most figures of DarksCheck are small numbers in a unit you may not have met. Four things to know before the tabs:

- **ADU** is the unit in which the camera writes how bright each pixel is. On the test camera the raw files go from 150, the black (a pixel that got no light), to 4095, the white (a full pixel). DarksCheck counts from the black: "0.12 ADU above the black". In a dark nearly everything is close to the black, so most figures are small, often under 1 ADU. They are worked out from millions of pixels, so even a tenth of an ADU is measured, and the [ADU scale explained](#adu-scale-explained) tab says why so little can still show in your image.
- **ADU-eq** is the ADU as it would be at ISO 400 and an exposure of 120 seconds. At ISO 1600 the same sensor gives 4 times more ADU, and in 240 seconds twice as many; ADU-eq takes that out, so that the limits mean the same at any setting and darks taken at different settings can be compared. The Summary's **1 ADU-eq** line gives the factor: in the screenshots, at ISO 1600 and 120.2 s, 1 ADU-eq is 4.01 ADU in the file.
- **Degrees.** The hot pixels are the sensor's thermometer: the warmer the sensor, the brighter they are, and on the test camera they get twice as bright for every 6 degrees. So when the hot pixels of the lights are 1.06 times as bright as in the master dark, the sensor was about half a degree warmer during the lights. DarksCheck gives every difference in this way. These are degrees of the sensor, read from the frames, not of the air.
- **The green pixels G1.** A colour sensor has red, green and blue pixels in a repeating square of four: on the test camera one red, two green and one blue (RGGB). Most figures are measured on one of the two greens, which DarksCheck calls G1; the lines say so.

<details>
<summary><b>Technical detail:</b> how ADU-eq and the degrees are worked out</summary>

One ADU-eq is this many ADU in the file:

```
ADU per ADU-eq = (SIGNAL / ISO STOP) ^ log2(ISO ÷ 400) × exposure ÷ 120 s
```

With the default of 2 the first part is just ISO ÷ 400. At ISO 1600 and 120.2 s: 4 × 120.2 ÷ 120 = 4.01. Every limit of the checks is set in ADU-eq, so that it means the same at any setting, but the hot-pixel limits never go below 5 ADU in the file, so that on a short exposure or a low ISO the noise is not taken for hot pixels. The dead-pixel limit (50 ADU below the black) and the biases' figures stay in ADU in the file, since they do not depend on the exposure.

The degrees come from how bright one set of hot pixels is against another, the ratio:

```
degrees = (DEGREES / DOUBLING) × log2(ratio) = 6 × log2(ratio)
```

A ratio of 1.06 gives 6 × 0.084 = +0.5 degrees; 2 gives +6 degrees; 0.5 gives −6. In the tests, three libraries of darks taken at 15.8, 13.3 and 9.5 °C halve their hot pixels for every 6.3 degrees, within a degree of the rule.

</details>

## The tabs

| Tab | What it tells you |
| --- | --- |
| [Summary](#summary) | Every check, one card each, with its coloured verdict. |
| [Frames](#frames) | One line per dark, and three charts: how warm, how noisy and how striped each frame was. |
| [Maps](#maps) | Pictures of the master dark, the master bias and their difference, to see where the frame is brighter. |
| [Hot pixels](#hot-pixels) | How many hot pixels there are, how hot and how steady; and how the noise falls as you add darks. |
| [Match with lights](#match-with-lights) | Each light against the master dark: do they fit? And the lights of another folder. |
| [Index](#index) | One number for how warm the sensor was, a name for the folder, and a second folder to compare with. |
| [ADU scale explained](#adu-scale-explained) | What the small numbers of the analysis mean for your image. |
| [Report](#report) | All of the above as plain text. |

Most cards end with a **verdict** line that starts with a coloured word:

- **green OK**: fine;
- **yellow WARNING**: something to look at, and the line says what to do;
- **red REDO**: take the series again (only check 4 says it);
- **grey UNMEASURED**: it could not be measured, and the line says why.

### Summary

Read this tab first. Its first card says what DarksCheck found in the folder; the second, check 2, answers the main question: do the darks fit the lights? Then come checks 3 to 9, and INDEX at the end. The checks are numbered in the order the cards show them.

[[img/DarksCheck/Summary1.PNG]]

#### The SESSION card: check 1

The card's first line, `=== DARKS: ...`, says how many darks were read, their size in pixels, the range of their values (from 150, the black, to 4095, the white, on the test camera), how the black and the white were found, and the camera's colour pattern. Then one line per item:

- **darks**, **biases**, **lights**: the folder and how many frames of which type. "(none)" means there are none.
- **camera**: as the camera wrote it into the files.
- **darks exposure**, **biases exposure**, **lights exposure**: the exposure and the ISO of each group, and "(all frames)" when every frame has them; otherwise how many have them. In the screenshot one light of the 82 has another exposure or ISO.
- **darks interval**, **lights interval**: when the first frame started and when the last one ended, how many frames there are, how often one started, and the pauses longer than 5 seconds between two frames. Between lights, pauses are normal: the mount dithers, you check the framing. Between darks they are not: a pause means Live View, a menu, or the camera left alone, so the sensor cooled a little. In the screenshot the 35 darks were taken one every 121 seconds, with no pause.
- **match**: whether the darks have the lights' exposure (within 2 %) and ISO. This is check 1's verdict: **OK** when they do, **WARNING** with both settings when they do not, **UNMEASURED** without lights. Darks with another exposure or ISO do not fit: take them again with the lights' settings.
- **bias**: **OK** when the biases are no longer than 1 second, **WARNING** above. A bias should hold nothing from the sensor's heat, so it should be as short as the camera allows.
- **1 ADU-eq**: what 1 ADU-eq is in the file at the darks' settings, 4.01 ADU here (see [Reading the figures](#reading-the-figures)).
- **value step**: near the black, by how much the file's values go up. On the test camera's raw files they go 2 by 2. Without lights, check 9 compares the master's noise with this step.

#### Check 2: how well the dark fits the lights

This is the main question: was the sensor as warm when you took the darks as when you took the lights? If it was, Siril can subtract the master dark as it is. If not, a plain subtraction leaves a trace of every hot pixel: a small rest when the dark was colder, a small hole when it was warmer.

How DarksCheck answers it: the hot pixels sit in the same place in every frame, darks and lights alike, and they are brighter when the sensor is warmer. So DarksCheck finds them in every light, where they are single bright pixels that are not part of a star, and compares how bright they are with the same pixels in the master dark.

- **hot pixels**: how many hot pixels show in the lights at the same place, in at least 80 % of the lights. In the screenshot 49 pixels, in at least 66 of the 82 lights.
- **in the dark master**: of those, how many the master dark has too, above 10, 20, 50 and 100 ADU-eq. Most should be there: they are the same pixels. Here 42 of the 49 are above 20.
- **master in lights**: the other way round: of the master's hot pixels above each limit, how many show in the lights. The faint ones are lost in the sky's noise, but the hottest should all show: 12 of 12 above 100 here.
- **not in the master**: the hot pixels of the lights that the master hardly has (under 20 ADU-eq in it): a star that did not move from frame to frame, or a pixel the dark does not have. 7 here.
- **lights against dark**: the key figure. How bright the master's hot pixels are in the lights, against the master, once ISO and exposure are taken into account. **1.00** means the same temperature; more means the lights were warmer, less that they were colder. It is the average over the night, with the first and the last light beside it. Here 1.06: the lights were about half a degree warmer. The first light read 1.10 and the last 0.97: the night cooled.
- **what is left**: what a plain subtraction leaves at the hot pixels, against the noise of one light. When the dark takes too little, a small rest of each hot pixel stays; when it takes too much, a small hole. Here a hot pixel keeps on average 0.28 of a light's noise, nothing you would see; only 7 of 183 keep more than the noise, and none more than 3 times. With dithering these traces land on a different place of the sky in every light and fade in the stack; without dithering they stay in the same place.
- **index darks**, **index lights**: the darks' index, and the index of a dark that would match the lights exactly: idx13 and idx14 here (see [The INDEX card](#the-index-card)).
- **verdict**: what to do with the dark in Siril, by the **lights against dark** figure:

| lights against dark | Verdict | What it means |
| --- | --- | --- |
| 0.9 to 1.1 | `OK: the dark can be subtracted as it is` | The dark is at the lights' temperature. |
| 0.7 to 1.4 | `WARNING: subtract the dark with -opt` | Siril's `-opt` multiplies the dark until it matches the lights. |
| 0.4 to 0.7 | `WARNING: use the dark for the cosmetic correction only (-cc=dark: ...)` | The dark is much warmer. It shows every hot pixel, so Siril can find them in it and repair them in the lights, but subtracted it would take out too much and leave black dots. |
| any other value | `WARNING: they do not match` | The dark is too cold (it misses the faint hot pixels) or too warm. |

The OK band can be wider than 0.9 to 1.1. When what a plain subtraction leaves stays under the noise of a light, the dark can be subtracted as it is a little outside it too, and the verdict says so, with the band that holds for these lights. In the screenshot that band reaches from 0.79 to 1.21: on these lights the hot pixels are faint against the noise of the sky, so a small mismatch leaves nothing to see.

A figure around zero means that the lights do not show the dark's hot pixels at all. The verdict then says `they do not match` with a sentence of its own: the camera's own noise reduction for long exposures was on (it subtracts a dark of its own inside the camera), the darks come from another camera, or the frames are turned another way.

The first lights of a night usually read lower than the rest, because the camera is still cold: on one of the test nights the first light read 0.72, and the lights from the 13th minute on read 0.92 to 1.07.

<details>
<summary><b>Technical detail:</b> how the hot pixels of the lights are found and compared</summary>

In every light, a pixel counts as a hot pixel when it stands above the middle value of its 8 nearest neighbours of the same colour by more than 6 times the noise there, is not close to full, and none of its immediate neighbours stands out by more than 3 times the noise: a star lights its neighbours, a hot pixel does not. A pixel found so in at least 80 % of the lights is one of the **hot pixels** of the first line.

The **lights against dark** figure works on the master's own hot pixels (above 20 ADU-eq, and well under full). In each light, how far each of them stands above its neighbours is divided by how far it stands above the black in the master, both in ADU-eq, so that ISO and exposure cancel out. A light's figure is the middle value over those pixels (the **hot** column of the lights table); the night's figure is the middle value over the lights.

**What is left**: at each of those pixels a plain subtraction leaves

```
trace = |lights against dark − 1| × the pixel's level in the master
```

which DarksCheck compares with the noise of a light on that pixel's colour, and gives the middle value over the pixels. The OK band, 0.9 to 1.1, is widened to where that middle value reaches the noise of a light, but never past 0.7 to 1.4. In the screenshot a hot pixel of the master is about 4.8 times the noise of a light, so the band reaches 1 ± 1 ÷ 4.8, that is 0.79 to 1.21; at 1.06 a pixel keeps about 0.06 × 4.8 ≈ 0.28 of the noise.

</details>

[[img/DarksCheck/Summary2.PNG]]

#### Check 3: light leaks and differences across the frame

The question: did light get into the camera while you took the darks, and is the master dark even across the frame?

A dark should be equally dark everywhere. Light from outside, through the viewfinder, the lens mount or a loose cap, or from a lamp nearby, makes one side or one corner brighter, or some frames brighter than the others. A dark with light in it takes that light away from every light it calibrates, so that side of the stack comes out too dark.

- **master dark**: how bright the master dark is at the centre, in the four corners (top-left, top-right, bottom-left, bottom-right) and on the four edges, in squares of 32 pixels, in ADU-eq above the black.
- **master bias**: the same for the master bias, in ADU.
- **dark - bias**: the same for their difference, which is what the sensor gathered from its own heat during the exposure. This is the line the verdict reads when there are biases: something that is in the bias too comes from how the sensor is read, not from light. In the screenshot the bias is brighter at the bottom-left (1.02 against 0.18 at the centre), and so is the dark; their difference is even, between 0.06 and 0.12 everywhere.
- **light per frame**: whether some frames are brighter than the warming of the camera explains: a lamp, the Moon, the dawn. Such frames are named. Here there are none.
- **glow / constant**: splits the brightest corner or edge in two. The part that grows as the sensor warms is the **glow** of its own electronics: it is in the lights too, and the dark takes it out as it should. The part that stays the same is, once the bias is taken off, light that got in. To tell the two apart, the camera must have warmed a little during the series. In the screenshot it stayed at the same temperature (its hot pixels changed by only 0.08 of the master), so the line says **UNMEASURED**, which is good news for the darks.
- **constant light**: the same on the four sides, where light coming through the viewfinder or the mount leaves a band. It finds light that is in every frame, which **light per frame** cannot see. Without biases it cannot tell this light from the way the sensor is read.
- **verdict**: **OK** when no corner or edge differs from the centre by more than 1.0 ADU-eq, no frame has more light than the others, and (with biases) no side has constant light above 0.15 ADU-eq. **WARNING** otherwise: the line names the side or the frames and the likely cause. The sensor's glow means that the darks are still good; light that got in means that the series should be taken again; a difference that is in the bias too is not light.

**What to do** when light got in: cover the viewfinder, check the lens cap, keep lamps away, and take the series again. When only a few frames carry light, move those frames out of `darks\` yourself and open the folder again: DarksCheck never moves your files.

<details>
<summary><b>Technical detail:</b> how the regions, the light per frame and the glow are measured</summary>

The maps are the green pixels G1 of the masters, averaged in squares of 32 × 32 pixels of the frame. The **centre** is the middle of the map, from 40 % to 60 % of its width and of its height; each **corner** and each **edge** is a strip a tenth of the map wide. The verdict compares each of them with the centre, on dark minus bias when there are biases, otherwise on the master dark, with a limit of 1.0 ADU-eq.

**Light per frame**: DarksCheck draws a straight line through the frames' brightness against their warming (how bright the master's hot pixels are in each frame, check 4), in a way that a few odd frames cannot pull. A frame is lit when it stands above the line by more than 5 times the average spread of the frames and by more than 0.1 ADU-eq.

**Glow and constant**: for each corner and edge, its difference to the centre in every frame is drawn against the warming in the same way. The part that grows in step with the warming is the glow, given at the master's temperature; the part that would remain with no warmth at all is constant. With biases, the bias's own difference is taken off the constant part, and what remains is light. Both need at least 6 frames, and a series whose hot pixels change by at least 0.1 of the master.

**Constant light** on a side (an edge with its two corners) counts above 0.15 ADU-eq, and only when it is more than 3 times what the measurement can be off by.

</details>

#### Check 4: the camera's warming during the series

The question: did the camera stay at one temperature while it took the darks?

A camera warms itself as it takes frame after frame: fast at first, then more and more slowly. A camera brought out of a warm house into the cold cools instead. Either way the first frames of a series are not at the temperature of the last ones, and the master, made of all of them, belongs to none. DarksCheck follows the hot pixels frame by frame and compares each frame with the **end of the series**: the average of its last 5 frames, the temperature the camera actually reached.

In the tests, a series of 40 to 60 minutes warmed by 2 to 4 degrees. A series taken at 2 °C right after the camera came out of the house cooled by 4 degrees in an hour, and its first 10 frames of 30 were to discard.

- **end of series**: which way the camera went (it warmed, it cooled, or it stayed at the same temperature), from the first frame to the end of the series, by how many degrees and in how long; and how far the master is from the end. In the screenshot the camera stayed at the same temperature: its hot pixels were at 0.97 of the master in the first frame and at 0.96 at the end, and the master is 0.4 degrees above the end.
- **to discard**: the frames more than 2 degrees from the end of the series, most often the first ones; where the master would be without them, and how much more noise it would then have. Here there are none.
- **verdict**:
  - **OK**: the master is within 1 degree of the end of the series, and every frame is close enough to the master for Siril (its hot pixels between 0.7 and 1.4 of the master's).
  - **WARNING**: the master is more than 1 degree from the end of the series, because the first frames pull it: discard the frames the line above names, or take a longer series. Or some frames are so far from the master that even Siril's `-opt` could not match them: the series started cold, or warm; discard them.
  - **REDO**, in red: more than half the frames are more than 2 degrees from the end of the series. The master then belongs to no temperature: take the series again. When the camera was cooling, the verdict says how long to let it sit where it takes the darks first; when it was warming, take a longer series.

**Discarding frames.** DarksCheck never moves your files: to discard a frame, move it out of `darks\` yourself (into another folder) and open the folder again. Fewer frames make a noisier master; the **to discard** line says where the master would be without them and how much more noise it would have, so that you can weigh the two.

<details>
<summary><b>Technical detail:</b> how the end of the series and the frames to discard are worked out</summary>

For every frame, DarksCheck takes the middle value, over the master's hot pixels, of how bright each is in the frame against the master: the **hot** column of the [Frames](#frames) tab. The end of the series is the middle value of the last 5 frames. A frame is to discard when it is more than 2 degrees from the end, that is under the end × 2^(−2/6) or over the end × 2^(2/6):

```
low  = end × 0.794
high = end × 1.260
```

In the screenshot, with the end at 0.96, that is 0.76 and 1.21. Leaving out k frames of N makes the master's noise √(N ÷ (N − k)) times larger: 2 frames of 20, about 5 % more.

**REDO** when more than half of the frames are to discard. **WARNING** when the master is more than 1 degree from the end, or when a frame is outside 0.7 to 1.4 of the master. Under 6 frames the end is not measured, and the verdict rests on the 0.7 to 1.4 alone. For the waiting time of a cooling series, DarksCheck draws a curve through the frames and takes three times its time constant, the time the camera takes to go about two thirds of the way.

</details>

#### Check 5: the noise of each frame

- **against the master**: how much each frame differs from the master, for each colour, from the quietest frame to the noisiest, in ADU. The frames of one series should all be alike.
- **read noise**: the noise the sensor adds every time it reads a frame, measured on pairs of biases taken one after the other; and the noise the exposure adds above it, from the sensor's heat and from the value step. It needs biases.
- **random banding**: whether the rows (horizontal) or the columns (vertical) of a frame differ from one another more than the noise alone would make them; 1 means no banding. This banding changes from frame to frame, so it fades as frames are averaged; the banding that is the same in every frame is check 7's. In the screenshot the rows read 3.4, faint stripes different in every frame, and the columns 1.0.
- **verdict**: **OK** unless a frame's noise is more than 1.5 times the average; **WARNING** names those frames. A frame much noisier than the others is worth a look, and can be left out of `darks\`.

#### Check 6: hot pixels

The Summary shows only two lines of it; the [Hot pixels](#hot-pixels) tab shows all of them.

- **stability**: of the master's hot pixels (above 20 ADU-eq), how many show in every frame, how many are missing from two frames or more (they flicker), how much they change from one frame to the next against the other pixels, and how many jump between two levels (RTS).
- **verdict**: always **OK**, "informative", with the number of hot pixels per megapixel. This check never warns: every sensor has hot pixels, and the dark is there to take them out.

<details>
<summary><b>Technical detail:</b> how the read noise, the banding and the hot pixels' figures are measured</summary>

**Read noise**: two biases taken one after the other are subtracted. What is the same in both cancels, and the noise of the difference, divided by √2, is the noise of one bias. DarksCheck takes the middle value over every such pair. The noise the exposure adds above it, on G1, is

```
√(noise from one frame to the next² − read noise²)
```

which in the screenshot is √(3.40² − 3.11²) ≈ 1.4 ADU.

**Random banding**: the averages of the rows of a frame, once the master is taken off, should differ from row to row only by the noise of a pixel ÷ √(the number of pixels in a row). The line gives how many times more they do; the same for the columns.

**How hot**: the middle value of the hot pixels' levels; the two values between which 80 % of them lie, leaving out the faintest and the hottest tenth; the value above which the hottest 1 % lie. **Stability**: in how many frames each hot pixel stays above half the limit, that is above 10 ADU-eq. **RTS**: a green pixel G1 whose value changes from one frame to the next by more than 6 times the noise of one frame.

</details>

[[img/DarksCheck/Summary3.PNG]]

#### Check 7: fixed pattern: what is the same in every frame

- **fixed banding**: how much the master's rows and columns differ from one another, once the slow changes across the frame are taken out: faint stripes that are the same in every frame. Here the brightest and the darkest row differ by 0.11 ADU-eq, far under the limit of 2.0.
- **glow**: the part of check 3's brightest corner or edge that grows as the sensor warms, or the whole difference when check 3 could not split it. On the test camera it sits at the top-left: +0.05 ADU-eq here.
- **verdict**: **OK** while the stripes stay under 2.0 ADU-eq between the brightest and the darkest row and the edges within 1.0 ADU-eq of the centre; **WARNING** names what goes over.

#### Check 8: dead and saturated pixels

- **master**: how many pixels of the master are **dead**, more than 50 ADU below the black (they do not respond), and how many are **saturated**, at the white (always full).
- **verdict**: **OK** when there are none; **WARNING** with the counts otherwise.

#### Check 9: how many darks are enough

- **noise when averaged**: how much noise is left after averaging some of the frames, beside how much was expected from the noise of a single frame. Here the average of 10 frames has 1.08 ADU, and 1.11 was expected. When the two agree, every dark adds to the master as it should. The [Hot pixels](#hot-pixels) tab draws every measured point as a chart.
- **master**: how much noise the master has per pixel, in bold: 0.72 ADU here, from 35 frames. Then how far apart two masters made from the two halves of the series are, one stacked with the median, the other with the mean.
- **with n frames**: a table of what the master would be with fewer or more darks. It has a row every 5 frames, the frames you have marked **(now)**, and two rows past them; when the frames needed lie further, they get a last row of their own.
  - **master's noise**: the noise the master would have with that many frames.
  - **against the master of now**: how much more or less that is than the noise of the master you have. With 20 frames instead of 35, the master would be 32 % noisier.
  - **the stack is noisier by**: only with lights. How much noisier the stack of your lights comes out than with an ideal dark master, that is, one made from very many frames, with no noise of its own. Here 2.9 % with the 35 darks; it would be 4.98 % with 20 and 9.7 % with 10.
  - **how it is**: **too few** under 10 frames, **few** under the frames needed, **enough** from there on.

  With lights, a dropdown stands above the table: **against an ideal dark master, the stack may be noisier by at most:**, with **5 %** and **10 %**. It sets the limit the rows and the verdict are judged at. Choosing changes check 9 at once, without reading the frames again; every analysis starts at 10 %.

  The note under the table says which stack it is: how many lights, and how much noise one light has. The figure is counted for lights taken without dithering; with dithering the difference is smaller. A figure that one decimal would show as the limit itself is shown with more decimals (4.98 % here), so it never reads "5.0 %" where the frames are not yet enough for 5 %.
- **enough from**: the frames needed. With lights, the fewest darks that keep the stack within the limit, and beside them the fewest for the other limit: here 10 for 10 % and 20 for 5 %. Without lights, the fewest that bring the master's noise under the file's value step. Never fewer than 10.
- **verdict**: **WARNING** under 10 frames: the master needs at least 10, so that one odd frame cannot spoil it. **WARNING** also when the darks are fewer than the frames needed: with lights it says by how much the stack comes out noisier and how many frames are needed; without lights, that the master's noise is above the file's value step (2 ADU on the test camera), with how many frames would bring it under. **OK** otherwise, as here. With lights, an **OK** also says how many frames would do and how many could be left out: here 10 would do, so up to 25 of the 35 can be left out. That is the figure to look at when check 4 lists frames **to discard**: drop them when enough are left.

Why it matters: the dark master helps. It takes out of every light the hot pixels and what the sensor's own heat adds, which are the same in every frame. But a master made from few darks keeps a little noise of its own, and the subtraction puts that noise into every light. It does not average out in the stack, since it is the same in every light. The more darks, the smaller it is; with very many it is gone, which is what "an ideal dark master" means here.

<details>
<summary><b>Technical detail:</b> the noise of the master</summary>

Averaging n frames of a random noise divides it by √n: four times the frames, half the noise. The master is stacked with the median, which leaves a little more noise than the mean, about 1.25 times as much:

```
noise of the master ≈ 1.25 × noise from one frame to the next ÷ √N
```

With N = 35 darks and 3.40 ADU from one frame to the next: 1.25 × 3.40 ÷ √35 = 0.72 ADU. The rows of **with n frames** are the same formula with another N: 1.25 × 3.40 ÷ √20 = 0.95 ADU.

**With lights.** The lights have their own noise, which falls as they are stacked. The master's noise does not fall, since the same master is subtracted from every light, so the two add up:

```
the lights' share        = noise of one light ÷ √(number of lights)
the stack is noisier by  = √(1 + (noise of the master ÷ the lights' share)²) − 1
```

The noise of one light is how much a pixel differs from its neighbours, the **noise** column of the lights table on the [Match with lights](#match-with-lights) tab, brought to the darks' ISO and exposure when the lights have others. In the screenshot there are 82 lights of 27.0 ADU each: the lights' share is 27.0 ÷ √82 = 2.98 ADU, and the stack comes out √(1 + (0.72 ÷ 2.98)²) − 1 = 2.9 % noisier.

The frames needed for a limit L (0.10 for 10 %) are the first N for which the master's noise is at most the lights' share × √((1 + L)² − 1):

```
N = (1.25 × noise from one frame to the next ÷ (the lights' share × √((1 + L)² − 1)))²
```

Here (1.25 × 3.40 ÷ (2.98 × 0.458))² = 9.7, so 10 frames for 10 %, and (1.25 × 3.40 ÷ (2.98 × 0.320))² = 19.9, so 20 frames for 5 %.

The formula is for lights taken without dithering, where the master's noise falls on the same pixels of the sky in every light. With dithering it falls on other pixels each time and averages out in part, so the real figure is smaller.

**Without lights.** The master's noise is under the value step s from N = (1.25 × 3.40 ÷ s)² frames on: here 4.5 for s = 2, so 5 frames would do, but check 9 asks for 10 anyway.

The points of **noise when averaged** are measured on the central 2048 × 2048 pixels of the frame, on G1: the average of the first n frames minus the average of the next n, divided by √2. What is the same in every frame cancels in that difference, which is why the measured points can sit a little under the expected ones.

</details>

#### The INDEX card

- **darks**: the darks' **index**, idx13 here: one number for how warm the sensor was, the brightness of the master's hot pixels worked out for ISO 400 and 120 s. The warmer the sensor, the higher the number.
- **label**: the folder's name, then `-idx` and the index: here the name ends in `-idx13`.
- **lights**: the dark the lights are like: here a dark of idx14, 1.06 times the darks.

With a partner (see [Darks from another folder](#darks-from-another-folder)) the card has more lines. The [Index](#index) tab says what the index is good for.

### Frames

[[img/DarksCheck/Frames.PNG]]

The FRAMES TABLE has one line per dark. Hover over a column's title to see what it is.

| Column | What it is |
| --- | --- |
| no. | The frame's number, in the order of the file names. |
| file | The file name. |
| time | When the exposure started, as written in the file: the camera's clock for a raw file, UTC for a FITS file from Siril. |
| mean | How far the frame is above the black, on average, in ADU. |
| noise | The frame's noise, in ADU, on the green pixels G1. |
| diff. | How much the frame differs from the master, in ADU. |
| bands | How many times more the rows differ from one another than the noise alone would make them; 1 = no banding. |
| hot | How bright the master's hot pixels are in this frame, against the master (1 = the same): how warm the sensor was. |
| end | How many degrees the frame is from the end of the series (check 4). |
| light | How much more light the frame has than its warming explains, in ADU-eq (check 3). |
| side | How far the side with the most constant light is from the centre in this frame, in ADU-eq (check 3); `-` when it could not be measured. |
| >20 | How many pixels of the frame go over 20 ADU-eq. |

A frame to discard (check 4) has its line tinted yellow, its **end** figure in bold, and its reason on a second line, for example `to discard: the hot pixels are at 0.826 of the master, below 0.85, that is more than 2.0 degrees below the end of the series (1.07)`. A frame that was left out says why at the end of its line: `skipped (...)` when **MAX FRAMES** left it out, `error: ...` when it could not be read or used.

Beside the table, three charts, one point per frame:

- **HOT PIXELS AGAINST THE MASTER**: the **hot** column. When the curve climbs, the camera warmed during the series; when it falls, it cooled. The lines mark the master (at 1), the end of the series, and the two limits 2 degrees above and below the end, marked "discard": a point beyond them is a frame to discard, and shows in yellow. In the screenshot the curve stays between 0.95 and 1.04 for the 70 minutes of the series: the camera stayed at one temperature.
- **HOW MUCH EACH FRAME DIFFERS FROM THE MASTER (ADU)**: the **diff.** column. A frame above the dotted line, 1.5 times the average noise, is much noisier than the others (check 5). Here they are all at about 3.5.
- **RANDOM BANDING (1 = NO BANDING)**: the **bands** column, with a dotted line at 1. Here they are all at about 3.4: every frame has faint horizontal stripes, different in each.

### Maps

[[img/DarksCheck/Maps.PNG]]

Three pictures of the whole frame, made of squares of 32 pixels of the green pixels G1: the **MASTER DARK** (the average of the darks), the **MASTER BIAS**, and **DARK MINUS BIAS**, which is what the sensor gathered from its own heat. The third stands beside the first two, or under them when the window is narrow, as in the screenshot. Under each map is its line from check 3.

Each map has its own contrast: the darkest 1 % of its squares is black and the brightest 1 % white, so that even tiny differences show. A map therefore always looks uneven: the figures under it say how much it really is. The small white dots are hot pixels.

How to read them: a brighter edge or corner on **dark minus bias** is light that got into the camera, or the sensor's glow. One that also shows on the **master bias** comes from how the sensor is read, not from light.

In the screenshot the master dark and the master bias are both brighter along the bottom and in the bottom-left corner. It is in the bias too, so it is not light: the bias reads 1.02 ADU at the bottom-left against 0.18 at the centre. Dark minus bias is even: between 0.06 and 0.12 ADU-eq everywhere (the **dark - bias** line of check 3).

Without biases, the master bias and dark minus bias have no map, and say why. **Write the files...** saves the three maps as PNG pictures.

### Hot pixels

[[img/DarksCheck/HotPixels.PNG]]

On the left, check 6 in full:

- **above the threshold**: how many pixels of the master are above 10, 20, 50, 100 and 500 ADU-eq, all colours together: 431, 183, 32, 12 and 0 here.
- **by colour, above 20**: the same for each colour: 28 red, 57 and 58 green, 40 blue.
- **how hot**: their average, 29 ADU-eq here; the two values between which 80 % of them lie (21 and 61); and the value above which the hottest 1 % lie (191).
- **stability** and **verdict**: as on the [Summary](#summary). Here 175 of the 183 show in all 35 frames, and 133 green pixels jump between two levels.

Under the lines, the tab says it in a sentence: this check is for information only and never warns. Every sensor has hot pixels, and the warmer it is, the more of them and the brighter. A pixel that flickers or jumps between two levels is never taken out exactly by a dark, which holds its average; dithering puts it on a different place of the sky in every light, where the stacking can reject it.

On the right, check 9 as a chart, **9. HOW THE NOISE FALLS WITH MORE FRAMES (ADU)**. Each point shows how much noise is left after averaging that many frames; the number of frames is under the chart. The dotted line shows how much should be left: the noise of one frame, falling the way a random noise falls, half the noise for 4 times the frames. The points can sit a little under the line, since they are measured without what is the same in every frame. Hold the mouse over a point to see its figures. In the screenshot the points follow the line: each dark adds to the master as it should.

### Match with lights

[[img/DarksCheck/MatchWithLights.PNG]]

This tab is check 2 in full: the darks against the lights.

At the top, the card **LIGHTS FROM ANOTHER FOLDER** asks the question the other way round: do these darks fit the lights of another night? See [Do these darks fit another night's lights?](#do-these-darks-fit-another-nights-lights). In the screenshot nothing is chosen: "(none: the open folder's lights)".

On the left, the lines of check 2, as on the [Summary](#summary).

On the right, **EACH LIGHT AGAINST THE DARK**: one point per light, in the order of the files, for how bright the master's hot pixels are in that light, against the master (1 = the same). The lines are the limits of the verdict:

- the two green lines, "as it is": between them the dark can be subtracted as it is. They stand at 0.9 and 1.1, or further out when what a subtraction leaves stays under the noise of a light, as here at 0.79 and 1.21; the sentence above the chart then says so;
- the two yellow lines, "with -opt", at 0.7 and 1.4;
- the red line, "cosmetic only", at 0.4.

A point is green between the green lines, yellow between a green line and a yellow one (or between 0.4 and 0.7), and red beyond.

The sentence above the chart says that the first lights of a night usually sit lower, because the camera is still cold. In the screenshot it is the other way round: the first lights sit higher, up to 1.28, and the points then fall slowly through the night to about 0.97. The sensor was warmest at the start of the night and cooled as the night went on. Nearly every light is green: the dark fits the whole night.

Under them, the LIGHTS TABLE, one line per light:

| Column | What it is |
| --- | --- |
| no., file, time | As on the [Frames](#frames) tab. |
| sky | How bright the sky is in the light: its average, above the black, in ADU. |
| noise | How much a pixel differs on average from its neighbours of the same colour, in ADU. The hot pixels are looked for against it. |
| bright | How many pixels are brighter than their neighbours by more than 6 times the noise, without being full: stars and hot pixels. |
| single | How many of those have no neighbour that stands out too: hot pixels, not stars. |
| hot | How bright the master's hot pixels are in this light, against the master: the point of the chart. |
| low, high | Half of the master's hot pixels lie between these two values in this light. |

Without lights, the tab shows only the card at the top and check 2's single line: `UNMEASURED: the session has no lights`.

### Index

[[img/DarksCheck/Index.PNG]]

**LABEL**: the name DarksCheck proposes for the folder, in large type: in the screenshot, the folder's name followed by `-idx13`. **Copy label** puts it in the clipboard, and a line under the top bar says "The label is in the clipboard; rename the folder with it if you wish." DarksCheck itself renames nothing: you rename the folder in Windows Explorer.

The **index** is a number for how warm the sensor was: how bright the master's hot pixels are, worked out for ISO 400 and 120 s. The warmer the sensor, the higher the index, and 6 degrees warmer doubles it. Since it does not depend on the ISO or the exposure, the index of darks taken at one setting can be compared with that of darks taken at another, or with the lights.

What it is good for: with the index in their names, your folders of darks tell you at a glance how warm each set was. On a night without darks, the lights' index says which set fits best: the one with the closest index. In the tests, three libraries of darks at ISO 1600 and 120 s, taken at 15.8, 13.3 and 9.5 °C, read idx67, idx47 and idx33; the darks in the screenshot read idx13.

The **label** is the folder's name, then `-idx` and the index rounded. When the darks sit in a `darks\` folder, it is the name of the folder above it. `idx-` means that the index could not be measured. A folder you already renamed with a label keeps only one: `MyDarkLibrary-idx67` stays `MyDarkLibrary-idx67`, not `MyDarkLibrary-idx67-idx67`, and if the index changed, only the number changes.

**INDEX**: the lines of the [INDEX card](#the-index-card) of the Summary.

**PARTNER**: a second folder of darks to compare with, a library or another night. **Choose partner...** picks it, and **No partner** drops it; either way DarksCheck analyses the open folder again at once. See [Darks from another folder](#darks-from-another-folder). In the screenshot there is none: "(none: choose a library or another session to compare the darks with)".

<details>
<summary><b>Technical detail:</b> how the index is worked out</summary>

DarksCheck ranks the master's pixels from the hottest down, leaving out the full ones, and takes the middle value of those at places 5 to 20 per megapixel, in ADU-eq: on the test camera's 24.2 megapixels, places 122 to 483. That is the index: 13.2 ADU-eq in the screenshot, shown rounded as idx13. The lights' index is the darks' index times the **lights against dark** figure of check 2: 13.2 × 1.06 = 14.0, so idx14.

</details>

### ADU scale explained

This tab says, with the figures of the folder you opened, what one ADU means for your image, and so why a few tenths of an ADU can matter. Its first card, the scale, has one line per item:

- **file**: the range of the file's values, where the camera's black and white sit, and what is left for light.
- **1 ADU-eq** and **value step**: as on the [Summary](#summary).
- **electrons**: what one ADU is in electrons, the particles the sensor turns light into. On the Nikon D3300, 1 ADU is 2.07 electrons at ISO 400 and 0.53 at ISO 1600. The line also gives how many electrons a pixel holds before it is full (the **full well**, 34446 on the D3300) and how much of the light falling on it a pixel catches (the **QE**, 56 %). DarksCheck does not measure these: they come from photonstophotos.net, worked out from DxOMark's measurements, and are known for the D3300 only. For another camera the line says that the camera is unknown.
- **read noise**: check 5's, in ADU and in electrons.
- **noise on one dark**: how much noise one dark has per pixel, and what a pixel gathers on average from the sensor's heat (with biases).
- **master noise**: how much noise is left per pixel in the master dark, and in the stack of your lights, made with the mean or with the median. These two, in bold, are the yardstick: an error in the master is compared with them, not with the noise of a single frame.
- **this set's limits**: the limits of the checks (a hot pixel, a light leak on the map, constant light on a side, light on a single frame), in ADU-eq and in ADU in the file.
- **what was found**: the light check 3 found, in ADU-eq, in ADU and in electrons, and how it compares with the noise of the masters; or "nothing over the thresholds".
- **sky**: how bright the sky is in a light, and its noise.
- **saturation**: where a pixel is full.

The second card, **WHY A FRACTION OF AN ADU MATTERS**, says it in four paragraphs, with the folder's own figures:

1. What ADU and ADU-eq are, and why an average can come out as a fraction of an ADU when the file goes in whole steps: the noise makes some pixels land on one step and others on the next.
2. An error in the master dark is not noise. The master is subtracted from every light, so an error in it reaches the stack whole, however many frames you add, while the noise falls as you add frames. And the eye sees areas, not pixels: on an area of 50 × 50 pixels an error shows 50 times better than on one pixel. That is why a step of 1 ADU with a straight edge shows when you stretch a dark sky hard.
3. What 1 ADU is against the sky of your lights, and how much noise is left in their stack.
4. Which limits mean "this is real light, measured" and which mean "it shows in the image", and the remedy when light got in: cover the viewfinder and take the series again.

### Report

The Report tab holds everything DarksCheck found as plain text, on one long page: the session, checks 2 to 9, INDEX, the FRAMES TABLE, the LIGHTS TABLE and ADU SCALE EXPLAINED. It is the same text, to the letter, that the console version prints. The lines the window splits (the verdicts of checks 3 and 4, the stability of the hot pixels) are joined with semicolons, and the small tables of checks 2 and 9 are written on one line.

You can select and copy any part of it (Ctrl+A selects everything, Ctrl+C copies), for example to keep notes on each night or to ask for advice on a forum. **Write the files...** saves it as `darkscheck-report.txt`.

## Darks from another folder

You do not have to take darks every night. Many photographers keep a **library**, folders of darks taken at home or at the end of another night, at several temperatures, and use the one that fits. DarksCheck helps in three ways. In each, the second folder holds only for the folder you opened: it is not kept when you close DarksCheck, and it is dropped when you open another folder.

### A night without darks

[[img/DarksCheck/NoLightsPresent.PNG]]

Open the folder of a night with `lights\` and no `darks\`, and DarksCheck has nothing to check yet. It says so on a red card:

```
the session D:\Astro\MySessionFolder has lights\ but no darks\; give a partner of darks (a library) to compare the lights with: --against DIR in the console, "Choose partner..." in the window
```

Press **Choose partner...** and choose a library, or the folder of another night that has darks. DarksCheck runs again at once, with the partner's darks in place of the night's own:

- checks 3 to 9 run on the partner's darks, so you also learn how good the library is;
- check 2 compares your lights with the partner's master: the answer to "can I use this library on this night?";
- the SESSION card says `darks: (none; the darks of the partner ... are used)`, and the `=== DARKS` line says that they are the partner's;
- on the Index tab, the INDEX card gives the partner's index on the line **darks (partner)**, with the partner's label at its end. The large label stays your night's own: its folder's name with the index its lights ask for, the number of the **lights** line, so that you can write it on the night's folder.

For example, in the tests the lights of one night, checked against a library of darks, read 0.43: the library was about 7 degrees warmer than the night, good for the cosmetic correction only.

### Comparing your darks with a library

A night that has its own darks can take a partner too: on the Index tab, press **Choose partner...**. DarksCheck compares the two sets on the pixels that are hot in both, and the INDEX card gets five more lines:

- **partner**: the partner's folder, index, frames, settings and label;
- **darks / partner**: how bright the night's hot pixels are against the partner's, and so by how many degrees the night's darks are warmer or colder;
- **shared pixels**: how many hot pixels the two have in common;
- **lights / partner**: the lights against the partner, worked out through the night's darks;
- **partner verdict**: check 2's verdicts, for the partner: could it take the place of the night's own darks?

**No partner** takes these lines away again.

### Do these darks fit another night's lights?

The same question the other way round: open the library, or a night with darks, go to the [Match with lights](#match-with-lights) tab, and press **Choose lights...** in the card **LIGHTS FROM ANOTHER FOLDER**. Choose the folder of a night (its `lights\` is taken) or a folder with lights in it. DarksCheck runs again at once, as if those lights sat in the open folder's `lights\`: the SESSION card, check 2, the chart and the lights table are now about them, and the folder's own lights are left out. The index and the label stay those of the open darks. **Lights of the open folder** goes back to the folder's own lights.

### Building a library

1. Take a series of darks at the ISO and the exposure you use for your lights, with the camera at the temperature of the nights you want the library for, and put them in a folder.
2. Open the folder in DarksCheck and read the Summary: no light leak (check 3), no warming that spoils the master (check 4), enough frames (check 9).
3. On the Index tab, copy the label and rename the folder with it. Do the same for each set.
4. On a night without darks, open the night's folder with any of them as its partner. The night's label says what index its lights ask for: choose the set with the closest index, and check it as the partner. Check 2 then tells you whether Siril can subtract it as it is.

## The files DarksCheck writes

**Write the files...** in the top bar asks for a folder and writes into it the report, the figures of every frame and the three maps. It proposes the folder you opened, but nothing is ever written there: choose a folder outside it, outside the partner's folder and outside the folder of lights you chose, for example `D:\Astro\Reports\MySessionFolder`. After writing, a line under the top bar lists the files.

| File | What it holds |
| --- | --- |
| `darkscheck-report.txt` | the text of the Report tab |
| `darkscheck-darks.csv` | every figure of every dark, for each colour, to open in a spreadsheet such as Excel or LibreOffice Calc |
| `darkscheck-biases.csv` | the same for the biases, when there are biases |
| `darkscheck-lights.csv` | the same for the lights, when there are lights |
| `darkscheck-map-dark.png`, `darkscheck-map-bias.png`, `darkscheck-map-dark-minus-bias.png` | the three maps of the Maps tab, each square of the map drawn as 4 × 4 pixels |

The file names are the same in both languages; the report follows the language of the window. The first line of each CSV file, with the names of the columns, stays in English, and its numbers use a dot for decimals.

<details>
<summary><b>Technical detail:</b> the columns of the CSV files</summary>

The colours are named from the camera's pattern: `R`, `G1`, `G2` and `B` on the test camera. The ADU figures are above the black.

`darkscheck-darks.csv`:

- `index`, `file`, `time`, `exposure_s`, `iso`: the frame and how it was taken; `error` and `skipped`: why it was left out, if it was; `mean_above_black`: the **mean** column.
- For each colour, for example `R_...`: `median` (the middle value), `sigma` (the noise), `mean`, `p999` (the level 99.9 % of the pixels stay under), `above10` to `above500` (how many pixels are above 10, 20, 50, 100 and 500 ADU-eq), `saturated`, `low` (the dead ones), `min`, `max`; then the same frame against the master: `resid_sigma` (the **diff.** column on G1), `resid_median`, `resid_mean`, and the banding, `row_std` and `col_std` (how much the rows and the columns differ) beside `row_expected` and `col_expected` (what the noise alone would give).
- `amp_ratio_median`, `amp_ratio_q25`, `amp_ratio_q75`: the **hot** column, and the two values between which half of the hot pixels lie.
- `edge_left` to `edge_bottom_right`: how far each edge and corner is from the centre, in ADU in the file.
- `excess_light`: the **light** column, in ADU-eq.

`darkscheck-biases.csv`: the frame, then for each colour `median`, `sigma`, `mean`, `p999`, `saturated`, `low`, `min` and `max`.

`darkscheck-lights.csv`: the frame, then for each colour `sky_median` and `sky_sigma` (the sky and its noise) and `local_sigma` (the **noise** column); then `candidates` (the **bright** column), `isolated_hot` (the **single** column), and `amp_ratio_median`, `amp_ratio_q25` and `amp_ratio_q75` (the **hot**, **low** and **high** columns).

</details>

DarksCheck also keeps:

- **its four settings** in `%LOCALAPPDATA%\DarksCheck\settings.json`;
- **a log** of what it did, for the day something goes wrong: `log\DarksCheck.Wpf.log` next to the program, or in `%LOCALAPPDATA%\DarksCheck\log` when the program's folder cannot be written. It holds at most five files of 1 MB.

Nothing is ever written into the folder you open, the partner's folder or the folder of lights you chose.

## When something goes wrong

| What you see | What to do |
| --- | --- |
| `cannot load libraw: Microsoft's Visual C++ runtime is likely missing or too old, ...` | Install Microsoft's Visual C++ runtime from <https://aka.ms/vc14/vc_redist.x64.exe> and start DarksCheck again. FITS files are read without it. |
| "The folder cannot be analysed", with `cannot find the folder ...` | The folder is gone, or its drive is not connected. Choose another folder. |
| "The folder cannot be analysed", with `no frame in ...` | There is no raw or FITS file in `darks\`, or in the folder itself for a library. Choose the folder that holds `darks\`. |
| "The folder cannot be analysed", with `the session ... has lights\ but no darks\; ...` | You took no darks that night. Press **Choose partner...** and choose a library: see [A night without darks](#a-night-without-darks). |
| "The folder cannot be analysed", with `the session ... has biases\ but no darks\` (or `flats\`) | The folder has no `darks\`, and no `lights\` with frames. Choose the folder that holds `darks\`. |
| A dark with `error: different size: ...` or `error: settings differ from the first frame: ...` on the Frames tab | A frame of another size, ISO or exposure is in `darks\`. It is left out of every figure; move it out of the folder. |
| A dark with `skipped (over 60 frames only one in 2 is read)` | Not an error: above **MAX FRAMES** darks, DarksCheck reads only some, to save memory. Raise **MAX FRAMES** if your computer has the memory: 48 MB a frame at 24 megapixels. |
| check 9: `WARNING: only 6 frames; at least 10 are needed, ...` | Take at least 10 darks next time. |
| check 9: `WARNING: 30 frames are few: the stack of the 87 lights comes out 12.8 % noisier than with an ideal dark master, over the limit of 10 %; 39 are needed` | Take as many darks as the verdict says next time. If the lights were dithered, the real figure is smaller than the one shown. |
| check 4: `REDO: ...` | Take the series again, as the verdict says: after the camera has sat a while where it takes the darks, or as a longer series. |
| check 2: `WARNING: they do not match: in the lights the dark's hot pixels do not show (...; perhaps the camera's noise reduction, another camera or rotated frames?)` | Turn off the camera's own noise reduction for long exposures, and check that the darks come from the same camera and that the frames are not turned. |
| check 2: `UNMEASURED: the session has no lights` | There are no lights in the folder. Open the night's folder, or choose the lights on the [Match with lights](#match-with-lights) tab. |
| read noise: `UNMEASURED: the session has no biases` | Add biases in `biases\`: the shortest exposure, at the same ISO, with the lens covered. Check 3 needs them too, to tell light from the way the sensor is read. |
| check 3: `UNMEASURED: the series warmed too little to tell the glow from the constant light (...)` | Nothing to do: the camera stayed at one temperature, which is good for the darks. |
| `ERROR: --out cannot be the session's folder or one inside it (...)` under the top bar, after **Write the files...** | Choose a folder outside the folder you opened. The window uses the console's words here. |
| A setting with a red border | It is not a positive number written with a dot, and the default is used. Write `1.8`, not `1,8`. |
| The analysis is slow, or the computer runs out of memory | Lower **THREADS** or **MAX FRAMES** in the top bar and open the folder again. |

**To report a problem**, attach the whole `log` folder (see [The files DarksCheck writes](#the-files-darkscheck-writes)): it holds what is needed to see what happened. It holds the paths of your files and the figures measured on them, not the images.

## Words used in DarksCheck

- **ADU**: the unit of the numbers the camera writes for each pixel. "Above the black" means counted from the value of a pixel that got no light.
- **ADU-eq**: an ADU worked out as if the frame had been taken at ISO 400 and 120 s (see [Reading the figures](#reading-the-figures)).
- **Banding**: faint stripes, rows or columns a little brighter or darker than their neighbours. **Random banding** changes from frame to frame; **fixed banding** is the same in every frame.
- **Bias**: a frame with the shortest exposure and no light reaching the sensor. It holds only what the sensor adds when it reads a frame.
- **Cosmetic correction** (`-cc=dark`): an option of Siril's `calibrate` command: Siril finds the hot pixels in the master dark and repairs them in the lights.
- **Dark**: a frame with the same exposure and ISO as the lights, with no light reaching the sensor. It holds what the sensor gathers from its own heat, the hot pixels and the fixed pattern, which Siril then takes out of the lights.
- **Dead pixel**: a pixel that does not respond: more than 50 ADU below the black.
- **Dithering**: moving the mount a little between lights, so that what the calibration leaves behind lands on a different place of the sky in every frame.
- **Electrons**: the sensor turns light into electrons, and the camera counts them in ADU.
- **End of the series**: the average of the last 5 darks, the temperature the camera reached (check 4).
- **Fixed pattern**: what is the same in every frame: faint stripes and the glow.
- **Full well**: how many electrons a pixel holds before it is full.
- **G1**: one of the two green pixels in each square of four of the colour pattern. Most figures are measured on it.
- **Glow**: a brighter corner or edge made by the sensor's own electronics; it grows as the sensor warms. On the test camera it is at the top-left.
- **Hot pixel**: a pixel that gathers much more from the sensor's heat than the others, always in the same place. The warmer the sensor, the brighter it is.
- **Index** (`idx`): DarksCheck's number for how warm the sensor was (see [Index](#index)).
- **Label**: the folder's name with `-idx` and the index, for you to rename the folder with.
- **Library**: a folder of darks kept to use on other nights.
- **Light** (light frame): a frame of the sky, one of those you stack.
- **Light leak**: light from outside that reaches the sensor during a dark: through the viewfinder, the lens mount or the cap.
- **Master**: one frame made by stacking many: the **master dark** from the darks, the **master bias** from the biases. Siril makes them for the calibration; DarksCheck makes its own to judge your frames.
- **Mean** and **median**: two ways to stack frames: the average of each pixel's values, or their middle value, which one odd frame cannot pull.
- **Noise**: the random grain in every frame; it falls as you average more frames.
- **-opt**: an option of Siril's `calibrate` command: Siril multiplies the dark until its hot pixels match those of the lights.
- **Partner**: a second folder of darks DarksCheck compares the open folder with.
- **QE**: how much of the light falling on a pixel it catches.
- **Read noise**: the noise the sensor adds every time it reads a frame, whatever the exposure.
- **RTS**: a pixel that jumps between two levels from one frame to the next.
- **Saturated pixel**: a pixel at the white, always full.
- **Stack**: the final image Siril makes by lining up and combining the lights.
- **Value step**: by how much the file's values go up near the black: 2 ADU on the test camera's raw files.

## The console version

DarksCheck also has a console version, `darkscheck.exe`. It prints the same report as the Report tab and can write the same files. It is not part of the Astro Darkroom zip, but can be built from the source; its options are in the [DarksCheck README](https://github.com/tcarean/AstroDarkroom/blob/main/DarksCheck/README.md).
