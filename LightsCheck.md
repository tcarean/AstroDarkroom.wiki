This page is the user manual of **LightsCheck**, one of the tools of the Astro Darkroom suite. It explains in plain words what the program does, what it needs, and what each of its tabs shows.

LightsCheck looks at the light frames of one night of astrophotography and tells you how they turned out. It is made for a camera on a star tracker, and for the way Siril lays out a session. It answers the questions you have the morning after:

- Which frames should I leave out of the stack, and why?
- Did the focus hold? Did dew form on the lens?
- Were my exposures long enough?
- Did I dither often enough to avoid walking noise?
- How much did the mount drift, and how good was my polar alignment?

LightsCheck only reads your files. It never changes, moves, renames or deletes a frame, and it never writes anything into `lights\` or `biases\`.

The screenshots show a real night: 87 frames of 2 minutes taken with a 135 mm lens on a star tracker. The limits come from tests with one camera. Raw files from other cameras are read too.

> **How to read this manual.** The main text needs no special knowledge. Here and there you will find a folded block marked **Technical detail**. Click it to open it: it shows how a figure is worked out, sometimes with a formula. You can skip every one of them; you do not need them to use LightsCheck. The words the program uses are explained at the end, in [Words used in LightsCheck](#words-used-in-lightscheck). The labels quoted here are the English ones; in Romanian the window says the same things.

## Contents

1. [Before you start](#before-you-start)
2. [The session folder](#the-session-folder)
3. [Opening a session](#opening-a-session)
4. [The top bar](#the-top-bar)
5. [The tabs](#the-tabs): [Summary](#summary), [Frames](#frames), [Dithering](#dithering), [Quality](#quality), [Rejected](#rejected), [Report](#report)
6. [The files LightsCheck writes](#the-files-lightscheck-writes)
7. [When something goes wrong](#when-something-goes-wrong)
8. [Words used in LightsCheck](#words-used-in-lightscheck)

## Before you start

### What you need

- **Windows 10 or 11, 64-bit.**
- **The Astro Darkroom suite.** Download the zip from the [latest release](https://github.com/tcarean/AstroDarkroom/releases/latest), unzip it into any folder and start `AstroDarkroom.exe`. There is nothing to install. The programs are not signed, so the first time you start them Windows SmartScreen may ask whether to run them.
- **Microsoft's Visual C++ runtime (x64)**, to read camera raw files (NEF, CR2, ARW and the others). Most computers already have it. If yours does not, the Astro Darkroom launcher says so and gives Microsoft's download link: <https://aka.ms/vc14/vc_redist.x64.exe>. FITS files are read without it.
- **The frames of one night**, in a folder laid out the way Siril lays it out (see [The session folder](#the-session-folder)). You do not need Siril to run LightsCheck. You need it only for the optional plate-solved image.

### Starting LightsCheck

- **From the launcher:** press LightsCheck's button in `AstroDarkroom.exe`. LightsCheck opens in the launcher's language, English or Romanian.
- **On its own:** start `LightsCheck.Wpf.exe` from the suite's folder. It speaks English. For Romanian, start it with `--lang ro`, for example from a shortcut whose target ends in `LightsCheck.Wpf.exe --lang ro`. You can also give it the session folder, and it opens that folder right away:

```
LightsCheck.Wpf.exe "D:\Astro\MySessionFolder" --lang ro
```

## The session folder

LightsCheck opens the folder of **one night**, laid out the way Siril and its scripts lay it out:

```
MySessionFolder\
    lights\      DSC_0001.NEF ... DSC_0087.NEF   <- required (or the frames right in the folder)
    biases\      DSC_0128.NEF ...                <- optional, recommended
    darks\       ...                             <- optional, only counted
    flats\       ...                             <- not used
    process\     ...                             <- not used
    result.fit                                   <- optional: the stack, plate-solved in Siril
```

| What | Needed? | What LightsCheck does with it |
| --- | --- | --- |
| `lights\` | yes | The frames it checks, every one of them. |
| `biases\` | no, but recommended | From two biases it measures the noise your sensor adds to every frame. Without them it cannot tell whether your exposures were long enough. |
| `darks\` | no | Only counted, never opened. LightsCheck tells you whether you have darks to take the sensor's fixed pattern out. |
| `flats\`, `process\` | no | Not touched. |
| a plate-solved FITS at the top of the folder, such as `result.fit` | no | Tells LightsCheck which way is east and which is north in your frames, and where in the sky they were taken. With it, the dither moves get their direction on the sky, and the polar alignment gets a full estimate. |

A few rules:

- **The frames** are camera raw files (`.nef`, `.cr2`, `.cr3`, `.arw`, `.dng`, `.raf`, `.pef`) or FITS files (`.fit`, `.fits`, `.fts`). When a folder holds raw files, only those are read; otherwise its FITS files. The two kinds are never mixed. A raw file is read when its sensor has the usual Bayer colour mosaic, or none at all (a monochrome sensor). Raw files from a sensor with another colour mosaic, such as Fujifilm's X-Trans, are not read: every such frame is listed as one that could not be read.
- The frames are taken **in the order of their file names**: frame 1 is the first file. Every tab uses these numbers. LightsCheck takes that order for the order of the night. When it is not (the camera's counter passed from `DSC_9999` to `DSC_0001` during the night, or the names have no leading zeros, so `Light_10` sorts before `Light_2`), the SESSION card shows a **WARNING** line that names the first two files out of order, and what is read from one frame to the next (the pauses, the trends, the drift, the dithering) may be wrong. To get it right, give the files names that sort in the order they were taken, in a copy of the folder, and open that copy.
- If there is no `lights\` folder but the session folder itself holds frames, those frames are taken as the lights. A stacked result among them, such as `result.fit`, is told apart by what the stacking program wrote in its header, and is not counted as a light.
- An empty `lights\` is an error. LightsCheck does not then fall back to the top of the session folder, because that is where the stacked results sit.
- If you choose `lights\` itself instead of the session folder, the frames are still read, but LightsCheck does not see the `biases\`, the `darks\` or the plate-solved image next to it. Choose the folder above it.

> **Tip: add a plate-solved image.** After you stack the night in Siril, plate-solve the result with Siril's Image Plate Solver and save it as a FITS file in the session folder itself, not in a subfolder. LightsCheck uses the first plate-solved FITS it finds there, by name. Then open the session in LightsCheck again: the dithering and polar alignment figures become more complete.

## Opening a session

1. **Start LightsCheck.** A window asks you for a folder right away: "Choose the Siril session folder (the one with lights\ and biases\)".
2. **Choose the session folder**: the folder of the night, the one that holds `lights\`.
3. **Wait.** The analysis starts by itself. A dark screen over the window shows how far it got: first "Opening the session...", then "Measuring the frames: 12 / 87", then "Registering the frames and analysing the series...", while the frames are lined up on their stars. A bar shows the progress.
4. **Read the results.** When the analysis ends, six tabs appear: Summary, Frames, Dithering, Quality, Rejected and Report. Start with **Summary**.

How long it takes: on the test computer (reading 4 frames at a time), a session of 87 raw files of 24 megapixels takes about two minutes. A slow disk makes it slower.

Good to know:

- **Stop**, on the wait screen and in the top bar, stops the analysis. Nothing is kept, and a line under the top bar says "The analysis was stopped."
- If you close the folder window without choosing, LightsCheck shows "Choose a session folder" and a **Choose folder...** button.
- If the folder cannot be used (it does not exist, or holds no frames), a red card says "The folder cannot be analysed", gives the reason, and offers **Choose another folder...**.
- A frame that cannot be read does not stop the analysis. The other frames are measured, and that frame is listed on the [Rejected](#rejected) tab with the error.
- **Choose folder...** in the top bar opens another night. The result of the first one is dropped.
- The settings of the top bar are read when a folder is opened. To use a changed setting, open the same folder again.

## The top bar

The top bar is the same on every tab; you can see it at the top of every screenshot below.

- **On the left**: the program's name and version, and the copyright. Under **SIRIL SESSION FOLDER**, the folder you opened.
- **In the middle**: four settings. Leave them as they are unless you need to change them. Hover over any of them for a short explanation.
  - **PIXEL (um)**: the size of one camera pixel, in microns (thousandths of a millimetre), written with a dot: `3.92`. LightsCheck needs it only to turn pixels into arcseconds on the sky. **Leave it blank**, and LightsCheck finds the size itself. A size written in a FITS file wins; what you type is used only when the files do not give one; after that, LightsCheck works the size out from the raw file (about 4.0 for a Nikon D3300), and if even that fails it takes 3.92, the D3300's. The `scale` line of the Summary tab says which size was used.
  - **THREADS**: how many frames are read at the same time. It starts at half of your computer's cores. More is faster, but takes more memory and slows the rest of the computer down.
  - **EAST** and **NORTH**: which arrow of the SynScan app moves your mount east, and which one moves it north. The defaults are those of a Star Adventurer GTi driven by the SynScan Pro app: `→` east and `↓` north, so `←` is west and `↑` south. They were tested on a target west of the meridian; east of it the camera sits on the other side of the mount and the north and south arrows may swap, which is not tested yet. They only change how the dither moves are named on the Frames and Dithering tabs and in the files; no figure changes. LightsCheck remembers your choice for the next start.
- **On the right**: the buttons.
  - **Choose folder...** opens another session.
  - **Stop** appears while an analysis runs.
  - **Write the files...** saves the report, a table with every figure and the list of frames to leave out into a folder you choose (see [The files LightsCheck writes](#the-files-lightscheck-writes)). It works once an analysis has finished.
  - **Help**, or the F1 key, opens this manual in your browser, at the section of the tab you are on. Before the tabs show (no folder yet, an analysis running or stopped, or a folder that cannot be analysed), it opens [Opening a session](#opening-a-session).
  - **About** shows the version, the licence and the parts LightsCheck uses from others.

## The tabs

| Tab | What it tells you |
| --- | --- |
| [Summary](#summary) | The answers to the big questions, each with a coloured verdict, and the details behind them. |
| [Frames](#frames) | One line per frame with all its figures, and a close-up of its stars. |
| [Dithering](#dithering) | Where each frame sat, how often and how far you dithered, and whether walking noise is likely. |
| [Quality](#quality) | Four charts that show how the night went, frame by frame. |
| [Rejected](#rejected) | The frames to leave out of the stack, each with its reason. |
| [Report](#report) | All of the above as plain text. |

### Summary

Read this tab first. Its top two cards give the whole night in a few lines; the cards below them give the details.

[[img/LightCheck/Summary1.PNG]]

**The SESSION card** says what LightsCheck found in the folder:

- **lights**, **biases**, **darks**: how many files of each kind, and of which type. "(missing)" means there is no such folder.
- **camera** and **lens**: as the camera wrote them into the files. For the lens: first the focal length and the aperture you shot at, then what the lens itself is.
- **exposure**: the exposure time and the ISO. When the frames do not all have the same, each one is listed, followed by "(different exposures)". In the screenshot, one frame was exposed for 133.2 s instead of 120.2 s.
- **interval**: when the first frame started and when the last one ended, how long the night lasted, the total exposure, and how much of that time the camera was actually exposing (86 % in the screenshot; the rest went on the pauses between frames).
- **WARNING**, only when it applies: the file names are not in the order the frames were taken. The line names the first two files out of order. The pauses and everything read from one frame to the next (the trends, the drift, the dithering) follow the names, so they may be wrong; see [The session folder](#the-session-folder).
- **scale**: how much sky one pixel covers, in arcseconds (6.11" for the test camera at 135 mm), where the pixel size came from, and the frame all the others were lined up on (normally frame 1).

<details>
<summary><b>Technical detail:</b> how the scale and the pixel size are worked out</summary>

The scale is the angle one pixel covers on the sky:

```
scale (arcseconds per pixel) = 206.265 × pixel size (µm) ÷ focal length (mm)
```

For the test camera at 135 mm: 206.265 × 4.00 ÷ 135 = 6.11".

When no file gives the pixel size, LightsCheck works it out from the two focal lengths the camera writes into every raw file: the real one and its 35 mm equivalent. Their ratio is the crop factor, so the sensor's diagonal is the diagonal of a full-frame sensor, 43.27 mm, divided by the crop factor. Spread over the diagonal of the image in pixels, that gives the size of one pixel:

```
pixel size (mm) = 43.27 mm × focal length ÷ (35 mm-equivalent focal length × √(width² + height²))
```

with the width and the height in pixels. For a D3300 frame (6016 × 4016 px, 135 mm, 202 mm equivalent) that is 4.00 µm. The order LightsCheck follows: the `XPIXSZ` of a FITS file, then the size you typed, then this figure, then 3.92 µm, the D3300's specification.

</details>

**The SUMMARY card** gives one line per question. Most lines start with a coloured word, the verdict:

- **green**: fine;
- **yellow**: borderline, worth a look;
- **red**: something to fix next time;
- **grey**: it could not be measured, and the line says why.

| Line | What it answers | Verdicts |
| --- | --- | --- |
| focus | Did the focus hold all night? | GOOD; WARNING when the stars' width changed by 15 % or more between the start and the end of the night |
| exposure | Were the exposures long enough for your sky? | GOOD; MARGINAL; NOT MEASURED without biases |
| dew | Did dew (or haze) form on the lens? | NO; POSSIBLE |
| trailed frames | How many frames have stretched stars? | how many frames are bad, marginal and good |
| dithering | Is walking noise likely in the stack, and are the hot pixels taken care of? | two verdicts in one, explained on the [Dithering](#dithering) tab |
| polar alignment | How far was the mount's axis from the celestial pole? | OK; MARGINAL; WARNING; or none, when only part of it could be measured |
| leave out of stack | How many frames to leave out, and how much exposure is left | — |

In the screenshot: the focus held (GOOD); the red channel was exposed just short of enough (MARGINAL, see EXPOSURE AND NOISE below); there was no dew; 22 of the 87 frames were trailed; the dithering leaves walking noise likely (red); and 65 frames, 2 h 10 min of exposure, are left for the stack.

Scroll down for the details.

[[img/LightCheck/Summary2.PNG]]

**FOCUS**

- **the stars' width (FWHM)**: how wide the stars are on average on the good frames, in pixels and in arcseconds. The smaller, the sharper.
- **first / last 10 good frames**: the width at the start and at the end of the night. If it changed by less than 15 %, the focus held: a change of 10 % leaves the stars of the stack under 5 % wider than those of the sharpest frames.
- **in the centre / in the middle / at the edge**: the width in three zones of the frame, from the centre outwards. Stars much wider at the edge than in the centre point to the lens (coma or a curved field), not to the focus.
- **verdict**: the same as on the SUMMARY card.

<details>
<summary><b>Technical detail:</b> how the stars' width and elongation are measured</summary>

LightsCheck works on the green channel, with the sky's light taken out. It finds the stars (spots brighter than five times the noise) and measures the shape of the 400 brightest ones that are not close to saturation. Each star is measured twice, and neither measurement has a size in pixels of its own, so a star reads the same whatever the lens and the pixel size.

**The core.** LightsCheck lays a soft-edged window over the star, shaped like a star itself, and looks at how the light spreads under it (its second moments). It then reshapes the window to the star it has just seen, in size, in elongation and in direction, and looks again, until the window and the star agree. The light far from the star, the sky's noise and the neighbouring stars, weighs nothing. This gives a long axis and a short axis, as two numbers λ1 ≥ λ2:

```
FWHM            = 2.355 × √((λ1 + λ2) ÷ 2)
core elongation = √(λ1 ÷ λ2)
```

**The whole star.** Around the core, in a circle whose radius is 2.4 times the star's width, LightsCheck takes every pixel that stands clearly above the sky (three times the noise measured in a ring around the circle) and looks at how that light spreads. A tail or a second copy of the star counts here; the noise does not.

```
elongation = √(λ1 ÷ λ2)
angle      = the direction of the long axis, against the image's horizontal
```

On a star stretched as a whole the two elongations agree. On a sharp star with a tail, or with a second copy beside it, the whole star is long and the core is not: that is how LightsCheck tells the two apart (see TRAILED FRAMES below).

A frame's figure is the middle value over its stars (half of them above it, half below), so a few odd stars do not move it. The night's width is the middle value over the good frames. "first / last" compares the first 10 good frames with the last 10; the focus held when the two differ by less than 15 %. The three zones are cut by the distance from the centre: up to about 28 % of the way to the corner, up to about 61 %, and beyond.

**How well it reads.** On stars drawn at a known width, from 2 to 15 px, the reading is within 1 % of the width from 4 px up, and 2 to 5 % above it on narrower stars, for a faint star as for a bright one:

| The star's width | What LightsCheck reads |
| ---: | ---: |
| 3 px | 3.07 px |
| 5 px | 5.04 px |
| 7 px | 7.03 px |
| 10 px | 10.02 px |
| 15 px | 15.01 px |

The extra under 4 px is the pixel's own width, which every star carries. A star with faint wings around it reads 10 to 16 % wider than its width at half its brightness, the same at every size, so widths compare from one night and one lens to another. What counts as a star follows the stars' width as well: a spot is taken for a star up to 20 times the square of the frame's star width, and a star's shape is kept up to three times that width (never under the 400 px and the 15 px these limits were at first). So wide stars are counted and measured like narrow ones: stars drawn 3 to 30 px wide were all counted. A satellite or plane trail that LightsCheck recognises as one is not taken for a star.

</details>

**EXPOSURE AND NOISE**

This card tells you whether your exposures were long enough. A longer exposure collects more light from the sky. Once the sky's light is strong enough, the small noise the sensor adds each time it reads a frame (the read noise) no longer matters.

- **sky background**: how bright the sky was on the green channel, at the start and at the end of the night, in ADU above the black level.
- **read noise**: the noise the sensor adds to every frame, for each colour channel (R, G1, G2, B), measured from two biases.
- **frame 1**, **frame 44**, **frame 87** (the first, the middle and the last frame; a frame exposed too briefly to be worth stacking is skipped): for each channel, the sky level, the **shot/read** figure, and how much extra noise the sensor adds.
- **what it means**: a shot/read figure of **10 or more** means the sky hides the read noise, which then adds less than 5 %. **Under 10**, that channel suffers from the read noise, and longer exposures would help.

In the screenshot, the red channel of frame 1 is just under 10 (9.4), so the verdict is MARGINAL: there the read noise adds about 5 % to red, a small loss. Green and blue, from 44 to 60, are well exposed.

<details>
<summary><b>Technical detail:</b> read noise, shot/read and the extra noise</summary>

The **read noise** comes from the first two biases. Their difference cancels everything the two have in common, the fixed pattern included, and leaves the noise of two reads:

```
read noise = spread of (bias 1 − bias 2) ÷ √2
```

It is measured on the central 600 × 600 px, for each colour channel. In a light frame, the spread of the sky is made of the read noise and of the sky's own noise (the shot noise), added in squares. So the shot noise is what is left once the read noise is taken out:

```
shot²       = total² − read²
shot/read   = shot² ÷ read²
extra noise = √(1 + 1 ÷ (shot/read)) − 1
```

| shot/read | extra noise from the sensor |
| --- | --- |
| 1 | 41 % |
| 2 | 22 % |
| 5 | 9.5 % |
| 10 | 4.9 % |
| 50 | 1.0 % |

The verdict reads the weakest channel of the first, the middle and the last frame: GOOD from 10 up, MARGINAL under 10.

</details>

**DEW**

- **halo**: how much light sits in a ring around the bright stars, compared to their core, at the start and at the end of the night; then how many stars were found, and the stars' width. Dew on the lens spreads the light: the halo grows, the stars get wider and fewer stars are found.
- **verdict**: POSSIBLE when the stars got more than 15 % wider and the halo grew as well; otherwise NO.

<details>
<summary><b>Technical detail:</b> the halo and the dew verdict</summary>

For each of the 40 brightest stars, the halo is the light in a ring from 2 to 4 times the star's own width around its centre, divided by the light within 1.2 times that width. The rings follow the star, so the halo is about 0 for a plain star of any width and stays the same when the stars only get wider, as with a change of focus; it grows when light spreads around the stars, as with dew or haze (a tenth of a star's light spread around it reads about 0.04). The frame's figure is the middle value over those stars. Dew is POSSIBLE when, from the first 10 to the last 10 good frames, the stars' width grew by more than 15 % **and** the halo grew by more than 0.02.

</details>

**TRAILED FRAMES**

- **bad**: the frames whose stars are 1.73 times longer than wide, or more (an elongation of 1.73; 1 = round). They leave the stack.
- **marginal**: the frames with an elongation between 1.45 and 1.73. They stay in the stack, unless you decide otherwise.
- **tail or double**, only when there are such frames: the frames whose stars have a tail, or a second copy, beside a sharp core. They are marginal however long the tail makes the star: only a small part of each star's light is out of place, and stacking with rejection removes it on most stars, so leaving these frames out costs more than it gains. When such a frame comes right after a move of the mount, its reason says that the mount was probably still settling when the exposure began; a longer wait after dithering avoids the tail.
- **trail direction**: the direction in which the stars of the bad frames were stretched, as an angle to the image's horizontal, and the mount axis it falls on, RA or DEC. The line also says which image axis is RA, and how LightsCheck found that out: from a plate-solved image, or from the direction of the trails, assuming the tracking made them, so that they lie on RA.

A trail on RA comes from the tracking (the mount's periodic error, a wrong tracking rate, or play in the gears); a trail on DEC comes from the polar alignment, the wind or a touch on the mount. The [Rejected](#rejected) tab says it for each frame.

<details>
<summary><b>Technical detail:</b> the trail direction and the RA axis</summary>

The direction of a frame's trail is the average direction of the long axes of its stars that are more than 1.2 times longer than wide (it needs at least 6 such stars). LightsCheck also measures how well those stars agree on it, from 0 (every direction) to 1 (all the same way). Above 0.8 the trail is clear, and once the RA axis is known the trail gets its mount axis: **on RA** within 25° of the image axis that is RA, **on DEC** within 25° of the other axis, **oblique** otherwise.

The RA axis comes from a plate-solved FITS at the top of the session folder. Without one, LightsCheck takes the average trail direction of the bad frames with a clear trail, when there are at least 2 of them and it lies within 25° of an image axis, and calls that axis RA.

</details>

**DRIFT AND ROTATION**

Even when nobody touches it, a mount never tracks perfectly: the stars slowly slide across the sensor. This slide is the **drift**.

- **drift between frames in a row, without dithering**: how fast the stars slid, in pixels per minute along the image's X and Y, and in arcseconds per minute. It is measured on the pairs of frames with no pause and no dither between them. "approximate" means there were too few such pairs, for example because you dithered after every frame.
- **drift over one exposure**: how far the stars slid during one exposure, and along which axis; and the longest walking-noise streak this drift draws in the stack.
- **field rotation**: how much the image turned during the night, and how far that moves a star in a corner during one exposure.
- **polar alignment**: how far the mount's axis was from the celestial pole, in arcminutes, and how far this moves the stars during one exposure. From the drift alone LightsCheck finds only a lowest value ("off the pole by at least 4.6'"). With a plate-solved image and a night of at least an hour, it also finds the highest value ("by 4.5' to 6.7'").
- **RA drift**: how much of the drift along RA the polar alignment can explain; the rest comes from the tracking (the rate, the periodic error, flexure).

The polar alignment verdict compares how far the alignment moves a star during one exposure with a third of the stars' width: **OK** when even the highest value stays under it, **WARNING** when even the lowest value reaches it, **MARGINAL** in between. In the screenshot there is no plate-solved image, so only the lowest value is known (0.40 px per exposure, well under a third of 3.12 px), and there is no verdict.

<details>
<summary><b>Technical detail:</b> the drift, the streak and the polar alignment</summary>

**Drift.** LightsCheck lines every frame up on the first one, using their stars, which gives each frame's position. The drift is the average change of position per minute over the pairs of frames in a row with no pause longer than 5 s and no move of 5 px or more between them: in those, nobody touched the mount. It needs at least 3 such pairs; with fewer, it uses every pair without a move and says "approximate". The drift over one exposure is the drift per minute times the typical exposure.

**Streak.** In a run of frames in a row that stayed within 10 px of the run's first frame, the fixed pattern slides by the drift from one frame to the next. The longest such run draws a streak of

```
streak = drift over one exposure × (frames in the run − 1)
```

Under 3 px it does not show.

**Polar alignment.** When the mount's axis is off the pole by an angle e, the stars slide along DEC and the field turns. How the error splits between the two depends on where the target stands in the sky (its hour angle), which the raw files do not record; but the two parts always add up, in squares, to the whole error. With ω the speed at which the sky turns (902.46" per minute) and δ the target's declination:

```
lowest value:  e_min = DEC drift ÷ ω
highest value: e_max = √(e_min² + (turning rate ÷ (ω × cos δ))²)
```

With the drift and the turning rate in arcseconds per minute, e comes out in radians (× 3438 for arcminutes). The highest value needs δ, which comes from the plate-solved image, and a night of at least an hour: over a shorter time the turning is too small to read. Each dither move along RA also turns the field a little, by its change of RA times sin δ; LightsCheck takes that out before it reads the turning rate. On the night of the screenshots, the dithers made most of the turning.

**The cost and the verdict.** The drift the alignment causes during one exposure, L, is compared with a third of the stars' width: OK when the highest value's drift stays under FWHM ÷ 3, WARNING when even the lowest value's reaches it, MARGINAL in between. The elongation it adds to a round star is

```
√(s² + L² ÷ 12) ÷ s,  with s = FWHM ÷ 2.355
```

</details>

### Frames

[[img/LightCheck/Frames.PNG]]

The Frames tab has one line per frame, in the order of the file names. Hover over a column's title (most have one) for a short explanation, and over a cell of **dithering** or **reasons** to read it whole when it is cut off. The table scrolls sideways.

| Column | What it says |
| --- | --- |
| **no** | the frame's number (1 = the first file) |
| **file** | the file's name |
| **time** | when the exposure started: the camera's clock for a raw file, UTC for a FITS file |
| **exposure** | how long the frame was exposed, in seconds |
| **class** | **good** (green), **marginal** (yellow), **BAD** (red) or **unread** (grey) |
| **elong.** | how elongated the stars are, on average, tails and second copies included: 1 = round, 1.73 = 73 % longer than wide |
| **FWHM** | how wide the stars are, on average, in pixels |
| **stars** | how many stars were found |
| **bg** | how bright the sky is, on green, in ADU above the black level |
| **pause** | how many seconds passed since the end of the frame before; with manual dithering, the time you took to move the mount |
| **step** | how far the frame moved from the frame before, in pixels |
| **dX**, **dY** | where the frame sat compared to frame 1, in pixels, along the image's X and Y; in brackets, the mount axis (DEC or RA) when it is known |
| **dithering** | how the mount was moved for the dither: along which axis and by how many pixels; with a plate-solved image also which way on the sky and with which SynScan arrow, such as `RA 17 px ← W` |
| **same spot** | for a frame in a run of frames that stayed in the same spot (less than 10 px apart): which one it is, of how many, and the frame the run started from |
| **reasons** | why the frame is bad or marginal, and any other remark |

In the screenshot, `3/5 from 8` on frame 10 means: frame 10 is the third of 5 frames in a row that stayed within 10 px of frame 8. Walking noise comes from such runs (see [Dithering](#dithering)). The frames themselves are fine and stay in the stack: the cure is to dither more often next time, not to stack fewer frames.

The **dithering** column in the screenshot has no arrows, because there was no plate-solved image in that folder: LightsCheck knew the axis of each move (RA or DEC), but not which way was east or north.

**How a frame gets its class**

| Class | When | In the stack? |
| --- | --- | --- |
| **BAD** | the elongation is 1.73 or more, and it is the star itself that is stretched, not a tail beside a sharp core; or the frame was exposed under half the usual time of the night ("too short to be worth stacking": it brings almost no signal, and Siril would stretch its noise up to the others' level when it evens the frames out before stacking) | no; it is listed on the Rejected tab |
| **marginal** | the elongation is between 1.45 and 1.73; or the stars have a tail or a second copy beside a sharp core, whatever their elongation ("the stars have a tail or a second copy"); or the stars are more than 1.3 times wider than that night's average ("wide stars": the focus, unsteady air, wind); or fewer than 60 % of the number of stars a frame has on average were found ("too few stars": clouds or haze) | yes, unless you decide otherwise |
| **good** | everything else | yes |
| **unread** | the file could not be read | no; it is listed on the Rejected tab with the error |

Some remarks in **reasons** do not change the class:

- **satellite or plane trail**: Siril takes it out when stacking.
- **exposure ... s instead of the usual ... s**: the frame was exposed longer, or a little shorter, than the others; Siril evens it out when stacking.
- **the sky background jumps by ... %** against the frames around it (noted from 8 %): a passing light, such as a car's headlights or a torch, or a different exposure; when the frame's own exposure explains the jump, the remark says so.
- **could not be aligned**: the frame has too few stars in common with frame 1, so it has no position on the Dithering tab.

**STAR CUT-OUTS**

Click a frame in the list and, on the right, up to six of its brightest stars appear, enlarged: two from the centre and one from each corner, taken from the green channel. Each cut-out is brightened on its own, so the star's shape shows well. Under each one: where it was taken, its width (FWHM), its elongation and the angle of its long side.

Use them to see with your own eyes what the figures say. In the screenshot frame 13 is selected: a BAD frame (1.73), and its stars are clearly stretched up and down, at about 80 degrees from the horizontal. Round stars in the centre with stretched ones only in the corners would point to the lens rather than to the mount.

<details>
<summary><b>Technical detail:</b> the cut-outs</summary>

Each cut-out is 25 × 25 px around the star, shown 5 times larger with square pixels, so nothing is smoothed. Its brightness is stretched from its own darkest 5 % to its own brightest pixel. The two centre stars are the brightest measured stars in the middle two fifths of the frame; each corner gives the brightest measured star of that corner's quarter, or none when it has none. The frame is read again from the disk when you click it, which takes a moment.

</details>

### Dithering

**Dithering** means moving the mount a little between frames, so the stars land on other pixels each time. A sensor has small defects that are always in the same place: hot pixels and faint marks, its **fixed pattern**. When the stack lines the frames up on the stars, these defects land somewhere else in every frame, and the stack wipes them out. Without enough dithering, the copies of a defect line up into fine parallel streaks in the stacked image: **walking noise**. The mount's slow slide, the drift, draws those streaks.

The Dithering tab shows how you dithered that night, and whether walking noise is likely.

[[img/LightCheck/Dithering.PNG]]

**On the left, three charts** (the screenshot is scrolled down a little, so the top of the first one is cut off):

- **POSITION MAP**: each dot is a frame, placed where it sat compared to the first frame. A line joins it to the next frame, and its number is written beside it. The colour shows the frame's class: green good, yellow marginal, red bad. The grid lines are 10 px apart (50 px when the frames spread over more than 400 px): two frames 10 px or more apart no longer put their hot pixels in the same place. A **hollow circle** instead of a dot marks a frame in a run of at least 3 frames in a row that stayed in the same spot (less than 10 px from the first of the run); walking noise comes from such runs. The axes say which one is RA and which DEC, when that is known.
- **HOW FAR IT MOVED FROM THE FRAME BEFORE**: one bar per frame. A **yellow** bar is a dither move: the frame moved by at least 5 px. A **grey** bar means no move: the frame only slid a little, with the drift. The two dotted lines mark 5 px (a move) and 10 px (another spot). Hover over a bar to see the frame, its step and the mount's move.
- **DISTANCE TO THE NEAREST OTHER FRAME**: one bar per frame: how close it is to the nearest other frame of the night, whenever that one was taken. Under 10 px, the two put their hot pixels in the same place.

What a good night looks like: on the map, dots spread over an area, with few of them on top of each other; on the middle chart, a yellow bar after (almost) every frame; on the bottom chart, many bars above the 10 px line. In the screenshot, many bars are grey, and 70 of the 87 frames have another frame within 3 px.

**On the right, the DITHERING card:**

- **meridian flip**, only when the mount was flipped during the night: which frames were taken after the flip. Their image is turned upside down, so LightsCheck does not measure their position: the dithering, the drift, the field rotation and the fixed pattern are then measured on the frames before the flip only. On the Frames tab each of them says `taken after the meridian flip (the image is turned upside down), so its position is not measured`; its class does not change.
- **pauses over 5 s**: how many pauses longer than 5 seconds there were between frames; how many **moves** of at least 5 px; the pauses after which the frame stayed put (you paused, but the frame did not move enough); the moves without a pause before them (the frame jumped although there was no pause in which to press anything); and how many frames could be lined up.
- **longest stretch without a move**: the longest series of frames with no dither between them, and how long it lasted.
- **how close the frames are**: half the frames have another frame within this distance; and how many frames stand alone, 10 px or more from any other.
- **area of the positions**: how far the frames spread, along X and along Y.
- **axes**: which image axis is RA, and how that was found out.
- **scale**: how far on the sky the mount must move the frame for a move of 5 px and of 10 px (31" and 61" at 135 mm on the test camera). Use it to set the size of your dither moves.
- **pattern in the stack**: how much of one frame's fixed pattern is left after stacking. The ideal is 1 divided by the number of frames (1.1 % for 87 frames), reached when no two frames sit on top of each other.
- **fixed pattern**: how strong your sensor's fixed pattern is on each channel, in ADU and compared to one frame's noise; how many hot pixels it has per million pixels; and whether the session has darks to take the pattern out.
- **verdict**: two verdicts in one, the worse one first; the chip takes its colour.

| Verdict | Meaning |
| --- | --- |
| **OK for walking noise** | The streaks that would show (3 px or more) sit in fewer than 25 % of the frames, and the stack keeps no more than one and a half times the ideal share of one frame's pattern. A random dither inside a small area has to come back near earlier spots; that is fine, since a return to within 10 px is not a return to the same pixels. |
| **NO walking noise** | No streak reaches 3 px, which does not show, but the frames pile up: the stack keeps more than one and a half times the ideal share of one frame's pattern. Common at short focal lengths, where the drift is tiny; darks take out what piles up. |
| **INSUFFICIENT for walking noise** | The streaks that would show sit in 25 % or more of the frames, too many for the rejection at stacking to drop them; the line gives the longest streak, its axis and the share of frames. |
| **OK for hot pixels** | No more than 3 frames in a row sat in the same spot (within 3 px). |
| **WARNING on hot pixels** | More than 3 frames in a row sat within 3 px of one spot, so their hot pixels add up. |

In the screenshot the verdict is **INSUFFICIENT for walking noise, OK for hot pixels**: the drift was 1.52 px per exposure, and frames 61 to 70 stayed in the same spot, so the stack can show streaks of up to 13.7 px along RA; 53 of the 87 frames (61 %) sat in runs whose streak reaches 3 px.

Under the verdict, five small tables:

- **how often**: how many times the next move came after 1 frame, after 2 frames, and so on. Ideally, every move comes after 1 frame.
- **how far**: the average size of a move, and how many moves were 5–10 px, 10–20 px and more than 20 px.
- **direction**: for each axis, how many moves were along it only, and how many went each way (+ or −); and how many moves were on both axes at once. Good dithering moves on both axes, each time in another direction.
- **how close the frames are**: at 3, 5 and 10 px: how many frames have another frame closer than that, in how many different spots the frames sat, and how many runs of 3 or more frames in a row stayed in one spot.
- **runs in the same spot**: each such run: the distance, the frames, how many they are and how long they lasted.

Under the tables, the card explains walking noise in five short paragraphs and says, in **bold**, what stops it. In short:

- Move the mount **after every frame**, on **both axes**, each time in **another direction**, at random.
- **How often you move matters more than how far.** 5 px are enough, as long as two frames in a row do not stay in the same spot. A big jump every 2 frames leaves pairs of frames in the same spot, and in them the drift draws short streaks.
- The longer the focal length, the more pixels the same drift makes. A drift of 3" per minute moves the frame about 1 px in a 2-minute exposure at 135 mm, but only 0.15 px at 20 mm. A short focal length forgives; a long one asks for a dither after every frame.
- **Darks** take the pattern out before it can make streaks. You do not need to take the filter off the lens: take the lens off with the filter on it, put the body cap on, cover the viewfinder's eyepiece, and shoot 20 frames at the end of the session, at the same ISO, with the same exposure time and at the same temperature. The flats stay good.

<details>
<summary><b>Technical detail:</b> the dithering figures and verdicts</summary>

**Positions.** Each frame is lined up on frame 1 by matching their 600 brightest stars. This gives the frame's position (its shift along X and Y) and how much it turned. The **step** is the distance between the positions of two frames in a row; a step of 5 px or more is a **move**.

**Spots and runs.** The frames are grouped into spots in the order of their numbers: a frame that is not within 10 px of the first frame of an earlier spot starts a new spot. A frame **stands alone** when every other frame is 10 px or more away. A **run** is 3 or more frames in a row within a given distance of the run's first frame.

**The walking noise verdict:**

- OK when the spots number at least 50 % of the frames, the frames that stand alone at least 30 % of the frames, and each axis carries at least 25 % of the moves (counting the moves on both axes for each);
- otherwise NO walking noise, when the streak (see the technical detail of DRIFT AND ROTATION) is under 3 px;
- otherwise INSUFFICIENT.

**The hot pixels verdict:** WARNING when more than 3 frames in a row sit within 3 px of one spot.

**Pattern in the stack.** Stacking n frames keeps 1/n of each frame's pattern, as long as the copies land on different pixels. Two frames closer than 1.5 px put their pattern on the same pixels, and their copies add up:

```
pattern left = (n + 2 × p) ÷ n²
```

with p the number of such pairs. With p = 0 it is 1/n. On the night of the screenshots: (87 + 2 × 16) ÷ 87² = 1.6 %, against the ideal 1.1 %.

**Fixed pattern.** LightsCheck takes the central 512 × 512 px of every frame and, without lining the frames up, keeps for each pixel its middle value over all the frames. The sky and the stars move with the dithers and the drift, so they drop out; the sensor's pattern stays in place, so it remains. Its strength is the spread of what remains, once the noise still left in it is taken out. A **hot pixel** is one that stands more than 10 times one frame's noise above its neighbours. It needs at least 7 frames, and frames that moved: when half of them sit within three times the stars' width of one spot (3 px at least), a bright star would stay on the same pixels and count as pattern, so the row says it cannot be measured and gives that distance and the number of frames. On a short night the strength is known only roughly: a sensor with no pattern at all can still read up to about 7 % of one frame's noise on 7 frames, 4 % on 12 and 2 % on 87.

</details>

### Quality

[[img/LightCheck/Quality.PNG]]

The Quality tab shows four charts. On each, a point is a frame, in the order of the file names (the numbers along the bottom). On the first two charts, the colour of a point is the frame's class: green good, yellow marginal, red bad.

- **THE STARS' WIDTH (FWHM, px)**: how wide the stars are in each frame. They come out wider when the focus slips or the air is unsteady (seeing). A trailed frame stands higher too, because its stars are stretched.
- **HOW ELONGATED THE STARS ARE**: 1 = round stars. Above the yellow dotted line (1.45) the frame is marginal; above the red one (1.73) it is bad and leaves the stack, unless its stars only have a tail or a second copy beside a sharp core, which keeps it marginal.
- **STARS FOUND**: how many stars were found in each frame. They drop when clouds or haze pass and when dew forms on the lens; they drop a little when the sky gets brighter, too.
- **THE SKY BACKGROUND, ON GREEN**: how bright the sky is in each frame (scroll down to see it). It rises as the target sinks toward the horizon, when the moon rises, or with light pollution. A jump on a single frame comes from a passing light or a different exposure.

How to read them:

- A **single spike** is one frame: a gust of wind, a touch on the mount, a car's lights.
- A **slow climb** over the night is a slow change: the focus shifting as the air cools, dew building up, the sky getting brighter.
- When the first two charts **rise together**, the stars were stretched: the frame is trailed. When only the width rises, the focus or the air changed.

In the screenshot, the width and the elongation rise together on the red frames: those frames are trailed, not out of focus. The focus itself held: the green points stay near 3.1 px all night.

### Rejected

[[img/LightCheck/Rejected.PNG]]

The Rejected tab lists the frames to leave out of the stack:

- every **BAD** frame, with its reason: its elongation, the 1.73 limit, the direction of its trail and the mount axis it falls on; or, for a frame exposed under half the usual time of the night, its exposure and the usual one;
- every frame that **could not be read**, with the error.

The **marginal** frames are not listed: they stay in the stack, your choice. Their numbers are on the "marginal" line of TRAILED FRAMES (on the Summary tab), and on the Frames tab their class is yellow. Look at their stars on the Frames tab before you decide, and keep them if the stars look fine to you.

Above the list, the tab explains the words: the elongation, the tail or second copy that keeps a frame marginal, the trail and its axis, which exposure leaves the stack and which stays, and, in bold, what each kind of trail points to:

- **a trail on RA**: the tracking (the mount's periodic error, a wrong tracking rate, or the play in the gears, backlash, on RA);
- **a trail on DEC**: the polar alignment, the wind, or a touch on the mount;
- **an oblique trail**: both, or a knock.

In the screenshot all 22 bad frames carry a trail on RA. Without a plate-solved image, LightsCheck assumes the trails lie on RA (see TRAILED FRAMES on the Summary tab); a plate-solved image makes the axis certain.

**Taking them out in Siril.** **Write the files...** in the top bar also saves the names of these frames in `lightscheck-rejected.txt`, one per line. Use it to untick those frames in the sequence in Siril before you stack. LightsCheck itself never moves or deletes a raw file.

### Report

The Report tab holds everything LightsCheck found as plain text, on one long page: the session, then SUMMARY, FOCUS, EXPOSURE AND NOISE, DEW, TRAILED FRAMES, DRIFT AND ROTATION, DITHERING, REJECTED and the FRAME BY FRAME table. It is the same text the console version of LightsCheck prints.

You can select and copy any part of it (Ctrl+A selects everything, Ctrl+C copies), for example to keep notes on each night or to ask for advice on a forum. **Write the files...** saves it as `lightscheck-report.txt`.

## The files LightsCheck writes

**Write the files...** in the top bar asks for a folder and writes three files into it. It proposes the session folder, which is a good place; do not choose `lights\` or `biases\`. After writing, a line under the top bar lists the files.

| File | What it holds |
| --- | --- |
| `lightscheck-report.txt` | the text of the Report tab |
| `lightscheck-frames.csv` | every figure of every frame, one line per frame, to open in a spreadsheet such as Excel or LibreOffice Calc |
| `lightscheck-rejected.txt` | the names of the frames to leave out of the stack, one per line |

The file names are the same in both languages; the text inside follows the language of the window. The first line of the CSV, with the names of the columns, stays in English, and its numbers use a dot for decimals.

<details>
<summary><b>Technical detail:</b> the columns of the CSV</summary>

- `index`, `file`, `time`, `exposure_s`, `iso`, `fnumber`, `focal_mm`: the frame and how it was shot.
- `class`, `reasons`: as on the Frames tab.
- `pause_s`, `step_px`, `step_x`, `step_y`: the pause before the frame and its step from the frame before.
- `dx`, `dy`, `rotation_deg`, `matches`, `rms`: its position and turn against frame 1, how many stars matched, and how far off they were on average, in px.
- `detected`, `bright`, `saturated_stars`, `measured`: the stars found, the bright ones, the saturated ones, and the ones whose shape was measured.
- `fwhm_med`, `fwhm_p90`, `fwhm_centre`, `fwhm_mid`, `fwhm_edge`: the stars' width, on average and the width 90 % of the stars stay under, and in the three zones.
- `elong_med`, `elong_p90`, `elongated_frac`, `angle_deg`, `coherence`, `trail_on`: the elongation (on average and the one 90 % of the stars stay under), the share of stars longer than 1.3, the trail's angle, how well the stars agree on it, and the mount axis (`RA`, `DEC`, `oblique` or empty).
- `halo`: the light around the bright stars.
- `bg_median`, `bg_centre`, `bg_min`, `bg_max`, `sigma_green`: the sky on green: on average, in the centre, lowest and highest, and its noise.
- `ch0_...` to `ch3_...`: for each colour channel, its name, its level, how many of its pixels are saturated, and its noise.
- `trails`: how many satellite or plane trails.
- `nearest_other_px`: the distance to the nearest other frame.
- `spot_run_index`, `spot_run_frames`, `spot_run_first`: the **same spot** column.
- `move_ra_px`, `move_dec_px`, `move_arrows`: the dither move in px (positive east and north) and its SynScan arrows.
- `error`: why the frame could not be read, if it could not.

</details>

LightsCheck also keeps:

- **one setting**, the EAST and NORTH arrows, in `%LOCALAPPDATA%\LightsCheck\settings.json`;
- **a log** of what it did, for the day something goes wrong: `log\LightsCheck.Wpf.log` next to the program, or in `%LOCALAPPDATA%\LightsCheck\log` when the program's folder cannot be written. It holds at most five files of 1 MB.

Nothing is written into the session folder unless you choose it in **Write the files...**.

## When something goes wrong

| What you see | What to do |
| --- | --- |
| `cannot load libraw: Microsoft's Visual C++ runtime is likely missing or too old, ...` | Install Microsoft's Visual C++ runtime from <https://aka.ms/vc14/vc_redist.x64.exe> and start LightsCheck again. FITS files are read without it. |
| "The folder cannot be analysed", with `cannot find the folder ...` | The folder is gone, or its drive is not connected. Choose another folder. |
| "The folder cannot be analysed", with `no frame in ...` | There is no raw or FITS file in `lights\` (or in the folder). Choose the folder of the night, the one that holds `lights\`. |
| read noise: `could not be measured (at least two biases are needed in biases\)` | Put at least two biases, taken with the same camera at the same ISO as the lights, into `biases\`. |
| `it is not known which axis is RA` | There is no plate-solved image, and fewer than two bad frames agree on a trail direction. Add a plate-solved FITS to the session folder (see [The session folder](#the-session-folder)). |
| polar alignment: `cannot be measured (under 3 pairs of frames in a row, with no pause and no move between them; ...)` | You dithered after (almost) every frame, which is good for the stack. To measure the drift and the polar alignment too, leave a run of 10 frames or more without dithering, for example at the start of the night. |
| a frame that `could not be read`, on the Rejected tab | The file is damaged, or it is not a frame. The other frames are measured as usual. |
| `the sensor's colour mosaic is not a Bayer one (Fujifilm X-Trans); LightsCheck measures only Bayer and monochrome raws.` | The camera's sensor is of a kind LightsCheck does not measure. Its frames are all listed as unread. |
| `WARNING : the file names are not in the order the frames were taken: ...` on the SESSION card | The names sort in another order than the night's. Give the files names that sort in the order they were taken, in a copy of the folder, and open that copy (see [The session folder](#the-session-folder)). |
| `the stars have a tail or a second copy: ...` as a frame's reason | The frame stays in the stack: the star's core is sharp, and stacking with rejection removes the tail on most stars. If the reason adds that the frame comes right after a move of the mount, wait a little longer after dithering before the next exposure. |
| the analysis is slow, or the computer struggles | Lower **THREADS** in the top bar and open the folder again. Each frame being read takes about 400 MB of memory. |

**To report a problem**, attach the whole `log` folder (see [The files LightsCheck writes](#the-files-lightscheck-writes)): it holds what is needed to see what happened. It holds the paths of your files and the figures measured on them, not the images.

## Words used in LightsCheck

- **ADU**: the unit of the numbers the camera writes for each pixel. "Above the black level" means counted from the value of a pixel that got no light.
- **Arcsecond (")** and **arcminute (')**: units of angle on the sky. 60" make 1', and 60' make 1 degree. The full Moon is about 30' wide.
- **Backlash**: the play in the mount's gears.
- **Bias**: a frame with the shortest exposure and no light reaching the sensor. It holds only the noise the sensor adds when it reads a frame.
- **Dark**: a frame with the same exposure, ISO and temperature as the lights, with no light reaching the sensor. It holds the sensor's fixed pattern and hot pixels, which Siril then takes out of the lights.
- **DEC** (declination) and **RA** (right ascension): the mount's two axes. RA turns to follow the stars across the sky; DEC points the camera further north or south.
- **Dithering**: moving the mount a little between frames (see [Dithering](#dithering)).
- **Drift**: the slow slide of the stars across the sensor, because no mount tracks perfectly.
- **Elongation**: how many times longer than wide the stars are (1 = round).
- **Fixed pattern**: the faint marks and the hot pixels a sensor always has in the same place.
- **Flat**: a frame of an evenly lit surface, which Siril uses to correct the darker corners and the dust shadows.
- **FWHM**: the width of a star, measured where it is half as bright as at its centre. The smaller, the sharper.
- **Halo**: the light in a ring around a star. It grows with dew or haze.
- **Hot pixel**: a pixel that is always brighter than the others.
- **Light (light frame)**: a frame of the sky, one of those you stack.
- **Periodic error**: a small, regular back-and-forth in the mount's tracking, caused by its gears.
- **Plate solve**: working out exactly which part of the sky an image shows. Siril does it and writes the answer into the FITS file.
- **Polar alignment**: pointing the mount's RA axis at the celestial pole. When it is off, the stars slowly slide along DEC and the field turns.
- **Read noise**: the small noise the sensor adds every time it reads a frame, whatever the exposure.
- **Seeing**: the unsteadiness of the air, which blurs the stars.
- **Shot/read**: how much the sky's own noise outweighs the read noise (see EXPOSURE AND NOISE on the [Summary](#summary) tab).
- **Stack**: the final image Siril makes by lining up and combining the lights.
- **SynScan**: Sky-Watcher's app (or hand controller) that moves the mount.
- **Walking noise**: fine parallel streaks in the stack, made by the fixed pattern when the frames were not dithered enough.

## The console version

LightsCheck also has a console version, `lightscheck.exe`. It prints the same report as the Report tab and can write the same three files. It is not part of the Astro Darkroom zip, but can be built from the source; its options are in the [LightsCheck README](https://github.com/tcarean/AstroDarkroom/blob/main/LightsCheck/README.md).
