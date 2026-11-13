This page is the user manual of **FlatCheck**, one of the tools of the Astro Darkroom suite. It explains in plain words what the program does, what it needs, and what each of its tabs shows.

A **flat** is a photo of an evenly lit surface, taken with the same lens, focus and aperture as the photos of the night. Siril divides every light frame by it, which takes out the darker corners every lens makes (the **vignetting**) and the shadows of the dust on the sensor. A good flat holds only those. A flat that also holds uneven light (a panel brighter on one side, the glow of the sky, a light leak) puts that unevenness into every frame it corrects, and a hard stretch brings it out.

FlatCheck checks the flats of a camera lens, once Siril has stacked them. It is made for the way Siril lays out a session. It answers the questions you have before you trust a flat:

- Does my master flat hold only the lens's vignetting, or did the light I shot it with leave a mark on it?
- Do its corners get as dark as the lens really makes them?
- Did it really correct my lights?
- Were my flats exposed right?
- What shape is the unevenness, if there is any?
- How far is my flat from one made from the lens's published measurements?
- If I turned the camera between groups of flats, what did the turning cancel?

Each answer is a figure, with the limit it is compared with, and most come with a coloured verdict.

FlatCheck only reads your frames: it never changes, moves, renames or deletes one. It writes a few files of its own into the session folder (see [The files FlatCheck writes](#the-files-flatcheck-writes)), and when you ask it to run Siril's script for you, Siril writes its usual files.

The screenshots show two real nights, both taken with the same camera:

- **a night at 20 mm**, with a wide-angle lens at f/2.8. Its 40 flats were taken on a tablet covered by a 1 mm sheet of PTFE (a white plastic that spreads the light evenly), in four groups of 10, with the camera turned by 90 degrees between the groups;
- **a night at 135 mm**: 87 lights, on the End to end tab.

The limits come from tests with one camera. Raw files from other cameras are read too.

> **How to read this manual.** The main text needs no special knowledge. Here and there you will find a folded block marked **Technical detail**. Click it to open it: it shows how a figure is worked out, sometimes with a formula. You can skip every one of them; you do not need them to use FlatCheck. The words the program uses are explained at the end, in [Words used in FlatCheck](#words-used-in-flatcheck). The labels quoted here are the English ones; in Romanian the window says the same things.

> **Before the first run: install Adobe's lens profiles.** They are free, and without them one of FlatCheck's main checks, the depth of your flat's corners against your lens, is less reliable. It takes a few minutes: see [Installing Adobe's lens profiles](#installing-adobes-lens-profiles).

## Contents

1. [Before you start](#before-you-start): [what you need](#what-you-need), [installing Adobe's lens profiles](#installing-adobes-lens-profiles), [starting FlatCheck](#starting-flatcheck)
2. [The session folder](#the-session-folder)
3. [Opening a session](#opening-a-session)
4. [The top bar](#the-top-bar)
5. [The tabs](#the-tabs): [Structure](#structure), [End to end](#end-to-end), [Exposure](#exposure), [Histogram](#histogram), [Synthetic](#synthetic), [Split](#split)
6. [The files FlatCheck writes](#the-files-flatcheck-writes)
7. [When to take new flats](#when-to-take-new-flats)
8. [When something goes wrong](#when-something-goes-wrong)
9. [Words used in FlatCheck](#words-used-in-flatcheck)
10. [The console version](#the-console-version)

## Before you start

### What you need

- **Windows 10 or 11, 64-bit.**
- **The Astro Darkroom suite.** Download the zip from the [latest release](https://github.com/tcarean/AstroDarkroom/releases/latest), unzip it into any folder and start `AstroDarkroom.exe`. There is nothing to install. The programs are not signed, so the first time you start them Windows SmartScreen may ask whether to run them.
- **Siril 1.4.4 or newer**, installed (<https://siril.org>). FlatCheck checks what Siril's preprocessing scripts make: the master flat and the calibrated lights. It can also run Siril's script for you.
- **Microsoft's Visual C++ runtime (x64)**, to read camera raw files (NEF, CR2, ARW and the others). Most computers already have it. If yours does not, the Astro Darkroom launcher says so and gives Microsoft's download link: <https://aka.ms/vc14/vc_redist.x64.exe>. FITS files are read without it.
- **Adobe's lens profiles: install them before the first run.** They are free, and they are Adobe's own measurements of each lens, which FlatCheck compares your flat with. FlatCheck starts without them, but one of its main checks then becomes less reliable. See [Installing Adobe's lens profiles](#installing-adobes-lens-profiles), just below.
- **The folder of one night**, as Siril lays it out, with the master flat in it (see [The session folder](#the-session-folder)).

### Installing Adobe's lens profiles

Do this once, before you use FlatCheck for the first time. It is free and takes a few minutes, most of them for the download.

**Why it matters.** One of FlatCheck's main checks compares how dark the corners of your flat are with how dark your lens really makes them (see [Structure](#structure)). For that it needs a measurement of your lens, a **lens profile**. FlatCheck carries the free lensfun profiles, in its `lensfun` folder, but those are measured by volunteers, each with their own camera and their own light. Adobe measures each lens itself. In the tests, on one lens, both lensfun profiles were about a quarter of a stop darker than Adobe's, enough to turn a PERFECT flat into an ACCEPTABLE one. Without Adobe's profiles:

- the corners of your flat are compared with lensfun's profiles alone;
- a camera that names the lens only by a number, as a Nikon does, cannot tell FlatCheck which lens you used: FlatCheck then goes by the lens's range of focal lengths and its aperture alone (11-20 mm f/2.8, for example), which several lenses share;
- the list of lenses on the [Synthetic](#synthetic) tab holds lensfun's lenses only.

**The easiest way: the free Adobe DNG Converter.** You need no Adobe account and no subscription.

1. Open Adobe's page for the converter, <https://helpx.adobe.com/camera-raw/using/adobe-dng-converter.html>, and under **Windows** click **Download latest DNG Converter for Windows x64**. The file is large, about 1.8 GB.
2. Run the downloaded file, `AdobeDNGConverter_x64_...exe`, and follow its steps.
3. That is all. Along with the converter, the installer puts Adobe's lens profiles, about 3,500 files, into `C:\ProgramData\Adobe\CameraRaw\LensProfiles\1.0`, where FlatCheck finds them. You never need to open the converter itself.
4. If FlatCheck was open, close it and start it again: it looks for the profiles when it starts.

**Already have Lightroom or Photoshop?** Lightroom Classic, Lightroom and Photoshop's Camera Raw bring the same profiles, and FlatCheck reads them where those programs keep them. You need nothing else.

**How to check.** Open a night whose `flats\` holds a raw file taken with a lens that has electrical contacts. On the [Structure](#structure) tab, the card **VIGNETTING against the lens profile** now lists rows marked **Adobe**, and when Adobe has a profile of your lens, one of them **gives the verdict**. If the card opens instead with a red paragraph, "Adobe's lens profiles were not found on this computer.", FlatCheck did not find them; the paragraph names the folders it looked in.

**A lens Adobe does not list.** Adobe adds new lenses with each new version of the converter. If yours is missing, install the latest version the same way.

<details>
<summary><b>Technical detail:</b> where FlatCheck looks for the profiles</summary>

Adobe's profiles are `.lcp` files, one per lens and mount. FlatCheck reads them from three places:

- `C:\ProgramData\Adobe\CameraRaw\LensProfiles\1.0`, where the DNG Converter and Camera Raw install Adobe's own profiles;
- `%APPDATA%\Adobe\CameraRaw\LensProfiles`, for profiles you add yourself;
- `C:\Program Files\Adobe\<program>\Resources\LensProfiles\1.0`, the copy Lightroom Classic and Lightroom keep inside their own program folder.

A file found in two of them is read once. FlatCheck only reads the profiles: it neither copies nor shares them.

</details>

### Starting FlatCheck

- **From the launcher:** press **Open** on FlatCheck's row in `AstroDarkroom.exe`. FlatCheck opens in the launcher's language, English or Romanian.
- **On its own:** start `FlatCheck.Wpf.exe` from the suite's folder. It speaks English. For Romanian, start it with `--lang ro`, for example from a shortcut whose target ends in `FlatCheck.Wpf.exe --lang ro`. You can also give it the session folder, and it opens that folder right away:

```
FlatCheck.Wpf.exe "D:\Astro\MySessionFolder" --lang ro
```

The window opens maximised: the maps and the histograms read better large.

## The session folder

FlatCheck opens the working folder of **one night** in Siril, the folder Siril's preprocessing script ran in:

```
MySessionFolder\
    flats\       DSC_0001.NEF ... DSC_0040.NEF    <- the flats, as the camera wrote them
    lights\      ...                              <- for Siril's script only
    biases\      ...                              <- for Siril's script only
    darks\       ...                              <- for Siril's script only
    masters\     pp_flat_stacked.fit              <- the master flat, here ...
    process\     pp_flat_stacked.fit              <- ... or here, depending on the script
                 pp_light_00001.fit ...           <- the lights Siril calibrated
```

| What | Needed? | What FlatCheck does with it |
| --- | --- | --- |
| `pp_flat_stacked.fit`, in `masters\` or in `process\` | yes | The master flat: the flats stacked and calibrated by Siril. The Structure tab measures it; the Histogram, Synthetic and Split tabs use it too. |
| `flats\` | no, but recommended | The raw flats. The Exposure tab checks them one by one; the Structure tab reads the lens and the aperture from the first one; the Histogram tab shows them; the Split tab divides them into groups. |
| `pp_light_*.fit` in `process\` | no | The lights Siril calibrated with the flat. The End to end tab measures them. |
| `lights\`, `biases\`, `darks\` | no | FlatCheck does not read them. Siril's script needs them, when you run it from FlatCheck. |

A few rules:

- **The master flat must be the one Siril calibrated**, named `pp_flat_stacked.fit` (`pp_` means "preprocessed"). Siril's preprocessing scripts make it. A flat stacked without being calibrated still holds the camera's offset, a small level that every pixel gets even in the dark. That makes the vignetting look about 1 % shallower than it is, while every test still says all is well. FlatCheck cannot see it, so give it the calibrated master.
- **Where the master is.** The scripts from Siril's script repository, such as `OSC_Preprocessing_WithoutDark.ssf`, leave it in `process\`; the scripts installed with Siril 1.4, such as `OSC_Preprocessing.ssf`, leave it in `masters\`. FlatCheck looks in both. When it finds one in each, it measures the newer one, and the Structure tab shows a yellow warning with both paths: two masters mean two runs of the script, perhaps on two sets of flats, and you need to know which one you are looking at.
- **The raw flats** are camera raw files (`.nef`, `.cr2`, `.cr3`, `.arw`, `.dng`, `.raf`, `.pef`), as the camera wrote them. Leave them in `flats\` after Siril has used them. FITS files in `flats\` are shown on the Histogram tab only.
- **The lights for the End to end tab** are the `pp_light_*.fit` files in `process\`: the lights calibrated with the flat, **before** Siril aligned them and **without** background extraction. The aligned ones, `r_pp_light_*`, are left out on purpose: aligning moves the frames, so the vignetting no longer sits at their centre, and the measurement would come out wrong without showing it.
- `process\` is not required: a folder with the master in `masters\` and nothing else still opens; the End to end tab then says it has nothing to run on.
- **The ISO does not matter** to FlatCheck: every figure it gives is a ratio, in which the ISO cancels out.
- Choose the folder **of the night**, the one that holds `flats\` and `process\` or `masters\`, not one of its subfolders.

## Opening a session

1. **Start FlatCheck.** It shows "Choose a session folder" and a **Choose folder...** button.
2. **Choose the session folder**: the folder of the night.
3. **Wait.** Three jobs start by themselves: the two tests one after the other, and the lens list beside them. A panel, **ANALYSING THE SESSION**, lists them, each with its state (waiting, running..., done) and, while it runs, a progress bar:
   - "Structure of the flat master, and the lens profile": the [Structure](#structure) tab;
   - "End to end on the series of lights": the [End to end](#end-to-end) tab. It reads every calibrated light, so it takes the longest: about two minutes for 32 frames on the test computer;
   - "The lens list for the Synthetic tab": it only reads the lens profiles, and writes nothing.
4. **Read the results.** "The tabs appear once everything has ended": Structure, End to end, Exposure, Histogram, Synthetic and Split. Start with **Structure**.

The other four tabs run nothing by themselves: each one works when you choose a file in it or press its button. Two analyses never run side by side: one you start while another is still running waits, and says "Waiting for the analysis that is running to finish...". On a 24-megapixel camera, one analysis takes up to about 1.25 GB of memory.

**When the folder cannot be used**, a red card stands in place of the tabs, says why, and offers **Choose another folder...**:

- **The folder does not exist**: it is gone, or its drive is not connected.
- **No preprocessing script has been run**: the folder has neither `process\` nor `masters\`, where Siril puts what its script makes.
- **The flat master is missing**: `pp_flat_stacked.fit` is in neither place.
- **The folder could not be read**: one of its subfolders cannot be opened (a permission, or a drive that is gone). The card gives the folder and Windows's message.

For the second and the third, the card offers to run Siril's script for you.

**Choose folder...**, in the top bar, opens another night. It is greyed out while the three jobs run, so the work they started is not lost.

### Running Siril's script from FlatCheck

When Siril's script has not run in the folder, or left no master flat, the red card holds a smaller one, **RUN THE SCRIPT FROM HERE**. It runs Siril's preprocessing script on the folder without opening Siril:

1. **Choose the script** from the list. It is the list of Siril's own script menu. FlatCheck proposes `OSC_Preprocessing_WithoutDark.ssf`, the script for a camera without darks, one of those Siril downloads from its repository. `OSC_Preprocessing.ssf`, installed with Siril, works too.
2. **Press Run in Siril.** A window, "Siril processing", shows what Siril does, like Siril's own log: which command of how many it is at, with its whole text, a progress bar, and Siril's messages. **Stop** stops Siril.
3. **At the end** the window says whether the script succeeded, or at which command it stopped. If it succeeded, close the window: FlatCheck opens the folder again, and the analysis starts on what the script made.

Good to know:

- FlatCheck brings no script of its own and changes none. It runs exactly the file Siril would run, with the `siril-cli.exe` of your own Siril installation.
- **Your Siril settings are safe.** Siril rewrites its settings file at the end of every script, and a failed save can delete it: in the tests that happened in 5 to 10 runs out of 100. So FlatCheck gives Siril a copy of your settings, in a temporary folder deleted at the end, and only reads yours. Two things you may notice: the next time you open Siril, it does not start in the folder FlatCheck ran the script in; and its log may say `Could not save the settings in …\siril.ini`, which concerns the copy and changes nothing.
- **Run in Siril** stays grey, and the card says why, when `siril-cli.exe` cannot be found, when Siril's settings list no script, or when a folder the script needs is missing or empty (for `OSC_Preprocessing_WithoutDark.ssf`: `biases\`, `flats\` and `lights\`).
- If Siril itself is open, a yellow line warns you: two programs writing into the same `process\` spoil its files. It does not stop you, because FlatCheck cannot know which folder Siril is working on.
- After **Stop**, what Siril had written stays in `process\`. Running the script again remakes every file.

## The top bar

The top bar is the same on every tab; you can see it at the top of every screenshot below.

- **On the left**: the program's name and version, and the copyright. Under **SIRIL SESSION FOLDER**, the folder you opened.
- **On the right**: **Choose folder...** opens another session; **Help**, or the F1 key, opens this manual in your browser at the section of the tab you are on (before a folder is open, or when a folder cannot be opened, at [Opening a session](#opening-a-session)); **About** shows the version, the licence and the parts FlatCheck uses from others, each with its licence.

There are no settings in the top bar. FlatCheck has three choices, each on its own tab: **I didn't use any filters on my lens** and **My lens** on Structure, and **Sky flat** on Exposure. It remembers them for each session folder.

## The tabs

| Tab | What it tells you | When it runs |
| --- | --- | --- |
| [Structure](#structure) | Whether the master flat holds only the lens's vignetting, and whether its corners are as dark as the lens's profile says. | by itself, when the folder opens |
| [End to end](#end-to-end) | Whether the flat really corrected your lights. | by itself, when the folder opens |
| [Exposure](#exposure) | Whether a raw flat was exposed right. | when you choose a flat |
| [Histogram](#histogram) | The flat stretched the way Siril's "Histogram" view stretches it, so any unevenness shows. No verdict. | when you choose a file |
| [Synthetic](#synthetic) | A flat made from the lens's published profile, and how far your master is from it. | when you press its button |
| [Split](#split) | What turning the camera between groups of flats cancelled, and what it did not. | when you press its button |

### Structure

Read this tab first. It answers the main question: is the master flat clean?

[[img/FlatCheck/Structure.PNG]]

The idea behind it is simple. A lens darkens the frame evenly around its centre, the same in every direction, like the rings on water. So a correct flat is the same in every direction from the centre. Anything in it that is not cannot be vignetting: it is uneven light, a light leak, a camera tilted toward the light, or light from around. The tab measures how much of the flat is not like that. It also checks that the corners are as dark as the lens makes them, no darker and no lighter.

**At the top**, three faint lines: the file measured; the size it was measured at (FlatCheck merges each square of four colour pixels into one and shrinks the frame to about 1500 pixels across, which keeps every shape that matters and makes the work fast); and the average and the highest level. Siril writes the master as numbers between 0 and 1, so a line such as `median / max ADU 0.0278 / 0.0433 (normalised float 0..1)` is normal: the file is not empty, and since every figure is a ratio, the scale does not matter.

**The VERDICT card** gives the answer in one coloured word:

| Verdict | Colour | What it means |
| --- | --- | --- |
| **PERFECT** | green | perfect quality |
| **GOOD** | light green | usable; Siril's background extraction removes what is left |
| **ACCEPTABLE** | yellow | usable, but check it on the [End to end](#end-to-end) tab before a hard stretch |
| **REDO** | red | take the flats again |

When the vignetting was compared with the lens's profile (see below), two lines under the word say where the verdict comes from: **shape**, the five tests, and **depth**, how dark the corners are against the profile. "The verdict is the worse of the two." A sentence then says what to do. In the screenshot both are PERFECT: "The flat looks like a clean vignetting; what departs from it is below the noise." When the verdict is REDO, the sentence names the likely causes.

**How to read the tab: what the figures decide and what the eye decides** is a folded guide. In short: the **figures** decide how much is wrong, and the verdict never depends on what you see on the map; the **map** shows what kind of thing it is, and so what to change for the next flats.

**TESTS**

Five tests, each a percentage with its own verdict, all five on the same scale (see THE VERDICT SCALE below). The verdict of the shape is the worst of the five. Under each test, a line says what it measures:

- **spread of the 4 corners**: how much the four corners differ from each other; on a correct flat they would be equally bright. The line under it gives each corner.
- **max azimuthal asymmetry**: picture rings around the centre, each cut into 12 slices like a pie; on a correct flat the slices of a ring are equally bright. The figure is the ring where they differ most. It looks only inside the largest circle that fits whole in the frame.
- **residual after the radial model**: how much of the frame does not look like a usual vignetting, over the whole frame, corners included. **The most important one.**
- **tilt (gradient)**: how much brighter one edge of the frame is than the opposite one. It also catches a lens whose centre is off the centre of the sensor.
- **worst spot (one tile)**: the small square that stands out most from the others. It catches a small, compact defect (a light leak, a spot of condensation), which the residual sets aside as an extreme.

Under the five rows, a paragraph says why the residual matters most, and what it cannot tell. It is an **upper bound** of the flat's error, not the error itself. It holds two things: what belongs to the camera (the lens's own unevenness, which Siril divides out of the lights correctly, so it does no harm) and what belongs to the world (the light you shot the flats with, which is not in your lights, so it does harm). One master cannot tell them apart. A second session with the same lens can: what comes back the same belongs to the camera.

In the screenshot all five tests are between 0.66 % and 0.87 %: PERFECT.

<details>
<summary><b>Technical detail:</b> the radial model and the five tests</summary>

FlatCheck first builds the **radial model**, the vignetting it expects: for each distance from the centre of the sensor, the average brightness of the ring at that distance. It uses the centre of the sensor, not the brightest point of the flat, because fitting the centre would swallow exactly the tilt it is looking for. Before it measures the rings, it averages the frame with a copy of itself turned by 180 degrees, so that a slope from one side to the other cancels out, and it takes out of every ring a saddle shape (two opposite sides brighter than the other two, as the sky can make). So neither can leave false rings in the model. Then:

```
residual map = image ÷ radial model          (1 = exactly as the model predicts)
```

The five tests, all in percent:

```
spread of the 4 corners = (brightest corner − darkest corner) ÷ average of the four corners
azimuthal asymmetry     = for each ring, (brightest slice − darkest slice) ÷ average slice;
                          the figure is the worst ring
residual                = the residual map averaged in small tiles: the gap between the tile
                          5 % from the bottom and the tile 5 % from the top
tilt                    = 2 × sinh(|b| + |c|)
worst spot              = how far the one tile that departs most is from the model
```

- A **corner** is the average value (strictly, the median) of a box 5 % of the frame's width by 5 % of its height, in that corner.
- The **rings** of the azimuthal test go from 15 % to 100 % of the radius of the largest circle that fits in the frame, 12 slices each.
- The **residual** leaves out the 5 % highest and the 5 % lowest tiles, so that the noise does not count. That is also why it cannot see a small defect, and why the worst spot exists: a finger-sized spot 10 % brighter, in one corner, left the residual at 0.04 %, while the worst spot read 9.3 %.
- The **tilt** comes from a smooth bowl fitted to the logarithm of the brightness. Its sloped part, with b the slope along the width and c along the height (the edges of the frame at −1 and +1), goes from e^−(|b|+|c|) to e^(|b|+|c|); the tilt is the gap between the two.
- The **local spot** (see INFORMATIVE below) cuts the frame into fine tiles and compares each one with the average value of the 7 × 7 tiles around it; the figure is the tile that departs most.

</details>

**VIGNETTING against the lens profile**

The five tests cannot see one kind of error: one that is the same in every direction from the centre, just like vignetting. A tablet or a monitor too close to the lens, for example, looks dimmer seen at an angle, so the flat comes out too dark toward its corners, evenly all round. Turning the camera does not help either. The only way to catch it is to compare how dark the corners of your flat are with how dark the lens itself makes them, as Adobe or lensfun measured it: the lens's **profile**. FlatCheck does this by itself when `flats\` holds a raw file, from which it reads the lens and the aperture.

- **I didn't use any filters on my lens**: ticked by default. A filter changes the vignetting (its ring shades the corners, its glass darkens the edges), and then the comparison means nothing. If you used one, untick the box: the card keeps only how dark your master is, for information, the verdict is the five tests' alone, and `Test result.txt` is written again without the comparison. FlatCheck remembers the box for this folder.
- **the master photographed**: how dark your master's corners are, in stops, and as a share of the centre. In the screenshot, 0.69 stops: the corners get 62 % of the light of the centre.
- Then **one row per profile** found for your lens: its source (**Adobe** or **lensfun**), the lens's name, the mount (or the camera maker) it is for, the profile used (focal length, aperture, focus distance), how dark that profile makes the corners, the difference from your master (in stops, and as the error it leaves in the corners), and its verdict. A note under the name says how the profile fits your sensor.
- The row that gives the verdict is marked: a bar on its left, a lighter background, bold text and the words **gives the verdict**.

Which profile decides:

- **Adobe's**, when the raw file named your lens and Adobe has a profile of it. Adobe measures each lens itself. lensfun's profiles are measured by volunteers, each with their own camera and their own light. A panel flat can only make the corners darker than the lens does, never lighter; yet with the wide-angle lens of the screenshots, both lensfun profiles were darker than the flats taken on a panel. The lensfun rows stay in the list, for comparison.
- **The nearest one**, otherwise: for a manual lens, for a lens you chose yourself, or when Adobe has no profile of the lens. Two profiles of the same lens can differ by about 0.2 stops, so a master that matches one of them is not wrong.

The sign of the difference tells you what to change:

- **plus**: your master darkens toward the corners **more** than the lens does. The light source is weaker seen at an angle: a panel (a monitor, a tablet) too close, or without a real diffuser. Matte sheets do not diffuse. A real diffuser helps (opal acrylic, a thick stack of white paper), or a white wall lit from the side; more turns of the camera do not.
- **minus**: the corners are **brighter** than the lens makes them: the light fills the corners. The dome of the sky (brighter toward the horizon all around), light from around, a reflection inside the lens hood.

In the screenshot, Adobe has two profiles for the lens (the lens and its later re-release, under two names), and both say 0.66 stops. The master is 0.03 stops darker, which leaves an error of 1.8 % in the corners of a light calibrated with it: PERFECT. The two lensfun profiles, at the bottom of the card (scroll down to see the second), say 0.91 and 0.85 stops; against them the master would be only ACCEPTABLE.

Under the rows, a line sums up the comparison (which profile decided, and how far apart the profiles are), and two fainter paragraphs put the figure in context: what the End to end test would make of the same error in a light, and that a profile describes the lens model, not your own copy, and ignores colour.

**A manual lens** (one without electrical contacts) does not tell the camera which lens it is. The camera writes only the focal length and the aperture you set in its menu for such a lens. FlatCheck then finds every lens for your camera's mount with that focal length and aperture and, when there is more than one, offers **My lens:**, a list to pick yours from. Pick it, and the comparison is done again with that lens alone; FlatCheck remembers your choice for this folder. Until you pick one, the nearest profile decides.

**A raw file that says nothing about the lens** (a camera on a telescope, or a lens without contacts whose data were not set in the camera) is named as such. You can still make the comparison on the [Synthetic](#synthetic) tab, where you choose the lens yourself.

**Without Adobe's profiles** on the computer, the card opens with a red paragraph that says so, and what that leaves: lensfun's profiles alone, and a raw file that names no lens (a Nikon writes only a number) matched by its focal range alone. Under it: install the free Adobe DNG Converter, from the link given, or Lightroom Classic, Lightroom or Photoshop's Camera Raw, then start FlatCheck again; and the folders FlatCheck looked in. The steps are in [Installing Adobe's lens profiles](#installing-adobes-lens-profiles).

<details>
<summary><b>Technical detail:</b> the depth of the vignetting and its verdict</summary>

The depth is measured in **stops**, the photographer's unit of light: one stop darker means half the light.

```
depth (stops) = log2(centre ÷ corners)
```

The **centre** is the average value of a box in the middle, 10 % of the frame's width by 10 % of its height; the **corners** are the average of the four 5 % boxes of the corner test. The profile is turned into an image of the same size and measured with exactly the same boxes, so the two figures compare like with like.

A difference of D stops between your master and the profile leaves, in the corners of a light calibrated with your master, an error of

```
corner error = 2^|D| − 1
```

That error goes on the same scale as the five tests (2 / 10 / 20 %). In stops, 2 % is 0.029 stops, written 0.03; 10 % is 0.138, written 0.14; 20 % is 0.263, written 0.26. So: under 0.03 stops PERFECT, under 0.14 GOOD, under 0.26 ACCEPTABLE, above that REDO.

Why not the End to end test's limits (2 % OK, 5 % PROBLEM)? Because the reference here is a profile, and two profiles of the same lens differ by about 0.2 stops, which is 15 % in the corner. A verdict finer than its reference would claim a precision nobody has. So the card gives both: the verdict on this scale and, in the faint lines under the rows, what the End to end test would say.

</details>

**THE VERDICT SCALE**

One table for both verdicts: each band, its range for the five tests in percent and, when the vignetting was compared, for the depth in stops, and what it means. The cell each verdict fell in is marked, so you see at once whether the shape and the depth agree.

| Band | the five tests | depth against the profile | what it means |
| --- | --- | --- | --- |
| PERFECT | under 2 % | under 0.03 stops | perfect quality |
| GOOD | 2 – 10 % | 0.03 – 0.14 stops | usable; background extraction removes what is left |
| ACCEPTABLE | 10 – 20 % | 0.14 – 0.26 stops | usable, but confirm with the End to end test before a hard stretch |
| REDO | over 20 % | over 0.26 stops | redo the flats |

**Background extraction** is Siril's tool that takes a smooth glow out of the stacked image. It removes a small leftover of the flat as easily as light pollution.

**INFORMATIVE (not tests)**: three figures with no verdict.

- **vignetting to corner**: how dark the corners are, in stops and as a share of the centre: the same figure as "the master photographed".
- **illum. centre offset**: how far the brightest point of the flat sits from the centre of the sensor. Only a hint: on a lens with almost no vignetting it grows a lot without the error growing, and once the brightest point leaves the frame it reads "undetermined". How large the imbalance really is, **tilt** says.
- **local spots (dust etc.)**: the most marked small spot left once the large shapes are taken out, and where it is. The sign says which kind: **minus**, darker than around it (dust, condensation, something in front of the lens); **plus**, brighter (a light leak, a reflection).

Above 2 %, a yellow warning about the spot appears under the verdict. It is a warning, not a verdict, because the answer depends on what you use the flat for. A dust shadow is **right** in a flat for the same session, whose lights have the same dust in the same place: the flat takes it out of them. It is **wrong** in a flat you keep for later nights, because by then the dust will have moved. Look at where the spot is on the map before you decide: only a round spot is dust. On the master of the screenshot, the deepest spot reads `-0.36 % (darker)`, far under the warning.

**At the bottom**: **Report saved:**, the path of `Test result.txt`, the report FlatCheck saved in the session folder; and **Text report (identical to the console's output)**, folded, with the same text. You can select and copy it.

**RESIDUAL MAP**

On the right, the map shows what is left of the flat once the usual vignetting, the one that is the same all around the centre, is taken out: **white** means exactly as much light as the model predicts, **red** brighter, **blue** darker. So whatever you see in colour cannot be vignetting.

- **scale:** **auto**, **+/-2 %**, **+/-10 %** (the default) or **+/-20 %**: the difference that gets the full colour. The fixed scales let you compare two sessions at a glance. On **auto** the colours stretch over each map's own range, so even a tiny difference looks strong: full red was 3 % on one master and 10 % on another of the same lens. Use auto to see the shape on an almost perfect master.
- Under the map, the **legend** gives the real ends of the scale, for example `blue = -10.0 %   white = 0 (exactly on the model)   red = +10.0 %`.
- The `flatcheck.png` that FlatCheck saves is always on the automatic scale, whichever scale you chose.

In the screenshot the map is almost white on +/-10 %: nowhere does the flat depart from the vignetting by more than about a percent.

**How to read the map**, open under it, lists the shapes you may see and what each one means:

| Shape | What it means |
| --- | --- |
| blotches with no direction | Small deviations with no particular direction: the diffuser's own texture and the noise. Background extraction removes them without effort; the figures say whether they can be ignored. |
| one side blue, the other red | One side of the frame is brighter than the other: what **tilt** measures. An uneven light source, light from around, or something lying askew over the lens. Whether it comes from the world (the sky) or from the camera (the diffuser, the lens hood), one master cannot say; a second session with the same lens can. |
| concentric circles or arcs | A ring centred on the sensor cannot stay on the map: it goes out with the vignetting. So a ring you see is centred elsewhere: something round in front of the lens is off its axis, or the light is not diffuse. Not yet seen on a real master. |
| a local spot in a corner or at an edge | A light leak: through the viewfinder, at the lens mount, past the diffuser. It belongs to the camera, so it comes back every session until you find its cause. |
| a round spot in the centre | Extra light right in the middle: a panel too close, the light behind a monitor. Exactly in the centre it does not show on the map at all and no test sees it, because it looks just like vignetting; only the vignetting figure grows. It shows only when slightly off-centre, and then as a crescent. Turning the camera does not remove it; the test is distance: one set of flats at 30 cm, one at 60. |
| fine grain everywhere | Noise, not a defect: too few frames, or too low an exposure. The figures stay small; only more frames help. |

Read the figures first, which say **how much**, and only then the shape, which says **why**.

### End to end

The Structure tab looks at the flat on its own. The End to end tab looks at what the flat did to your lights. Once Siril has divided a light by the flat, the sky in its corners should be as bright as in its centre. If the corners stayed darker, the flat corrected too little; if they came out brighter, it corrected too much. This is the real proof; the structure tests only anticipate it.

[[img/FlatCheck/end-to-end.PNG]]

The tab works on every `pp_light_*.fit` in `process\`, one after the other, and fills its table as it goes. **At the top**: the folder, how many frames, and which file names it took.

**The VERDICT card**:

| Verdict | Colour | When |
| --- | --- | --- |
| **OK** | green | the corners differ from the centre by less than 2 %, on average over the series |
| **SUSPECT** | yellow | by 2 to 5 % |
| **PROBLEM** | red | by more than 5 % |
| **UNDETERMINED** | grey | the series cannot tell; the card says why (see below) |
| **NOT APPLICABLE** | grey | the frames cover too wide a field for this test (see below) |

Under it, a sentence says what the verdict means. In the screenshot: OK, "The sky background stayed as bright in the corners as at the centre: the flat removed the vignetting as it should."

**field covered**: how wide a piece of sky the frame covers, from corner to corner, in degrees, when FlatCheck can work it out. In the screenshot it reads "undetermined (FOCALLEN=135mm, without the pixel size)": Siril writes the focal length of a camera raw frame, but not the size of its pixels, so the field cannot be worked out exactly. FlatCheck then assumes the largest usual sensor (full frame) and decides by the focal length alone: from 120 mm the test is safe, under 60 mm it is refused, and in between it runs with a warning.

**SERIES SUMMARY**: four figures, each with a line under it that says what it is and how it is judged.

- **radial component, mean**: the figure the verdict is given on, once the series has at least 5 frames: how much darker (plus) or brighter (minus) the corners are than the centre, on average over all the frames. With a **plus**, the flat corrected too little: the flats were shot at another aperture than the lights, or the flat holds something that is not vignetting. With a **minus**, it corrected too much: almost always the flat-darks or the bias are missing.
- **spread (min .. max)**: the lowest and the highest frame. The flat is the same in every frame, so when these two are far apart, what changes from one frame to the next is the sky, not the flat.
- **error of the mean**: how sure the mean is. The more frames, and the closer they are to each other, the smaller it gets. Above 2.00 points the mean is too uncertain to be compared with the 2 % and 5 % limits, and the verdict is UNDETERMINED.
- **correlation with the sky gradient**: whether the radial figure moves together with the sky. If it does (above 0.70), what is measured is the sky, not the flat, and the verdict is UNDETERMINED. It is checked only when the sky changed enough during the night (by at least 10 points); on a sky that stood still there is nothing to compare.

Under them: "The same flat was applied to every frame, so its error is the same in all of them. What changes from one frame to the next comes from the sky. That is why the mean over the series says more than a single frame."

In the screenshot: 87 frames and a mean of +1.13 %, so the corners stayed about 1 % darker than the centre, under the 2 % limit. Single frames went from −1.30 % to +4.31 %, but the mean is sure to 0.15 points. The sky's slope changed by only 6.6 points during the night, so the correlation was not checked. The verdict is OK.

**FRAMES**, on the right: one line per frame. Hover over a column's title for its explanation.

| Column | What it says |
| --- | --- |
| **frame** | the calibrated light, in the order of the file names |
| **radial** | how much darker (plus) or brighter (minus) this frame's corners are than its centre, in percent. A single frame also holds the sky of that moment, so the verdict reads the mean, not one line. |
| **sky** | how much brighter the sky is on one side of the frame than on the other, in percent: light pollution, the Moon, a nearby horizon. Information only, it never enters the verdict (above 40 % it counts as large). If it changes from one line to the next, the sky changed during the night. |
| **tiles** | the frame is cut into small squares, and the squares with a nebula or other extra light are set aside, so that only the sky remains. This is how many were used, of how many. With few left, the figure stands on less data. |

**The map** under the table shows what is left of the vignetting after the flat, averaged over the series. It is not a picture of the sky: no stars, no nebula, only the shape. **White**: the corners are as bright as the centre. **Blue** corners: they stayed darker (the flat corrected too little). **Red** corners: they came out brighter (the flat corrected too much). The colours stretch over the map's own range, so a strong colour can still be a small figure: in the screenshot the corners are deep blue, and the legend under the map says that this blue is −1.2 %.

**Text report (identical to the console's output)**, folded under the summary, holds the same as text.

**Why the series, and not one frame.** In the screenshot the figure sat near −0.3 % for the first nine frames, rose smoothly to +4.31 % over the next 27, and settled near +0.4 % for the last 51. A single frame from the middle of that hump would have read SUSPECT, on a flat the series proves good. What moves smoothly like that is the sky.

**When the test works, and when it cannot.** The test separates two things in the sky background: the slope of the light pollution (brighter on one side) and what the flat left (darker or brighter corners). They have different shapes, so it can, as long as the light pollution is roughly an even slope across the frame. On a wide field, the glow of the sky curves inside the frame like a dome, and a dome has exactly the shape of vignetting: no program can tell the two apart. So the test needs:

1. **A narrow field.** Under about 20 degrees from corner to corner it is safe; above 40 degrees FlatCheck refuses, and the verdict is **NOT APPLICABLE**. On an APS-C camera that means a lens of about 100 mm or longer. A telescope is almost always fine.
2. **The target high in the sky**: the glow grows fast toward the horizon.
3. **A decent sky**, with the town outside the frame.
4. **A target that does not fill the frame**: on the core of the Milky Way, the "background" is galaxy.

On the night at 20 mm, the wide-angle lens covers about 70 degrees: too wide, so the flat is judged on the Structure tab alone. On the night at 135 mm, the lens covers about 12 degrees, and the test works. That night is also a case where the two tabs disagree: the Structure tab read REDO on the depth against the lensfun profile, 0.95 stops darker than the profile said, while the lights show that the flat corrects the vignetting to about 1 % in the corners. When the lights say OK, trust them: the profile was wrong for that setup, not the flat.

**Without darks**, the lights must still get a bias in Siril, taken at the same ISO as the lights. Otherwise their offset is divided by the flat and pushed into the corners, which come out brighter: a minus here. Siril's `OSC_Preprocessing_WithoutDark.ssf` does it for you.

<details>
<summary><b>Technical detail:</b> how the radial component is measured</summary>

FlatCheck cuts each light into tiles and takes, in each one, the level that 15 % of its pixels stay under: a low value, which the stars and most of a nebula do not reach. That gives the sky background, tile by tile. It then fits to it, all at once:

```
background = a + b·X + c·Y + d·R² + e·R⁴
```

with X and Y the position in the frame and R the distance from the centre, all measured in half-diagonals (from the centre to a corner), so that R is 1 in the corners. `a` is the level of the sky; `b` and `c` are its slope (the **sky** column); `d` and `e` are the darkening or brightening toward the corners (the **radial** column):

```
radial (%) = −(d + e) ÷ a × 100
```

Four times over, the tiles that stand too high above the fit (more than 2.5 times the average scatter) are dropped: they hold a nebula, and a nebula only adds light.

For the series:

```
mean              = the average of the radial column
error of the mean = the spread of the frames (their standard deviation) ÷ √(number of frames)
correlation       = how closely the radial and the sky columns rise and fall together,
                    from −1 to +1 (Pearson's coefficient)
```

The verdict needs at least 5 frames, an error of the mean under 2.00 points and, when the sky column spans 10 points or more, a correlation under 0.70 either way. Then, on the mean taken without its sign: under 2 % OK, under 5 % SUSPECT, above that PROBLEM.

</details>

### Exposure

[[img/FlatCheck/Exposure.PNG]]

This tab checks whether a flat was exposed right: bright enough to come out clean, not so bright that its centre burns. It measures the camera's raw data, so choose a flat in **RAW FLATS**, on the left. The list holds only the camera raw files of `flats\`: a master will not do, because stacking evens out the level, and the level is exactly what is measured here.

- **Sky flat - thresholds for the sky, not for a panel**: tick it for flats taken on the twilight sky. There a lower level is right: the sky fades quickly and is full of faint stars, so the master comes out clean from the number of frames, not from a longer exposure. Without this box, a sky flat at 22 % would be wrongly called underexposed. FlatCheck remembers it for this folder.

**The VERDICT card** gives one of these, read from the level in the middle of the frame:

| Level in the centre | Flats on a panel | Flats on the sky (**Sky flat** ticked) |
| --- | --- | --- |
| under 15 % | TOO LOW | TOO LOW for a sky flat |
| 15 – 30 % | TOO LOW | OK for a sky flat |
| 30 – 50 % | ACCEPTABLE, but rather low | OK for a sky flat |
| 50 – 60 % | OK | rather high, but acceptable |
| 60 – 65 % | OK | TOO HIGH |
| 65 – 80 % | ACCEPTABLE, but rather high | TOO HIGH |
| over 80 % | TOO HIGH | TOO HIGH |

Whatever the level, the verdict is **TOO HIGH (the centre is burnt!)** when more than 0.05 % of the centre sits at 98 % of saturation or above. OK is green, the "acceptable" verdicts yellow, TOO LOW and TOO HIGH red. Under the verdict, what to do, often in stops (one stop is twice, or half, the exposure time).

In the screenshot: ACCEPTABLE, but rather high, "You could lower it by ~0.3 stops." The green channels sit at 69.8 %, a little above the 50 – 65 % target.

**LEVELS**

- **CENTRE 20 %, the brightest channel**: the figure that decides. It is taken in the middle of the frame, because the corners of a flat are always darker (that is the vignetting): the level over the whole frame is pulled down by them, and exposing by it would push the centre into saturation.
- **global median (informative)**: the average level over the whole frame, for comparison.
- **clipping in the centre (≥ 98 % of white)**: how much of the centre is burnt.

All the levels are in percent of the sensor's useful range: 0 % is the black level, 100 % saturation. Both are read exactly from the raw file.

The sensor has red, green and blue pixels, and under a given light one colour fills up first. That one limits the exposure, so it decides. In the screenshot it is green: G1 and G2 at 69.8 %, against 48.2 % for blue and 33.0 % for red.

**HISTOGRAMS PER CHANNEL**: one histogram for each colour channel (R, G1, G2, B), on the same 0 – 100 % scale as the figures. The two buttons above them choose what you look at:

- **Raw data (what the tool measures)**: the sensor's own data.
  - The **pale, wide curve** is the whole frame; the **solid, narrow** one is only the middle of the frame, where the verdict is read. Each is drawn to its own full height, so compare their positions, not their heights.
  - The **vertical line** is the level in the middle of the frame. On the brightest channel it is the figure of the verdict.
  - The **green band** is the target; the **yellow** and **red** bands are the "acceptable, but" and the too low or too high ranges. They move when you tick **Sky flat**.
  - The **red stripe** on the right is the last 2 % before saturation. If the solid curve reaches it, the verdict is TOO HIGH, however well the middle figure sits.
  - The pale curve is much wider than the solid one because of the vignetting, not because the flat is underexposed: the gap between the two peaks is how deep the vignetting is.
- **What the camera showed on its screen**: the histogram of the small JPEG preview the camera put inside the raw file, the very image it drew its own histogram from. It has no target band, because exposing by the screen is exactly what not to do.

Under the histograms, a paragraph explains how this particular file is exposed. **How to read the histograms**, folded, explains every line and colour of the drawing.

**SENSOR vs SCREEN, CENTRE 20 %** puts the two figures side by side, for each channel. The camera's screen sits much further right than the sensor, because the camera brightens the dark and middle tones for the screen, exactly where a flat sits. On one sky flat taken with a 135 mm lens, the blue channel was at 32.1 % in the raw file and at 98.0 % on the camera's screen, with pixels at 255: it looked burnt out, and had 1.6 stops to spare. So the camera's histogram is a one-way alarm: if it does not touch the right edge, nothing is burnt; if it does, you know nothing.

**THE SCALE AND THE CHANNELS**: the black and white levels read from the file (on the test camera: black 150, white 4095), the figures of each channel, and where the order of the colours came from.

**Text report (identical to the console's output)**, at the bottom, holds the same as text.

FlatCheck refuses a file that is not a raw flat: one already calibrated, or one opened in Siril and saved, which mixes the colours (debayers it) and evens out the level. The card then says "THE FILE DOES NOT LOOK LIKE A RAW FLAT" and what to do: use the camera's own raw file.

<details>
<summary><b>Technical detail:</b> the figure that decides</summary>

The sensor's pixels sit under coloured filters, in squares of 2 × 2: one red, two green, one blue (the order depends on the camera). FlatCheck splits the frame into these four positions and takes the average value (strictly, the median) of each. When the brightest is more than 1.15 times the darkest, the file is a raw mosaic, and the brightest channel decides, because it reaches saturation first.

```
level (%) = (median − black level) ÷ (white level − black level) × 100
```

The figure that decides is that level for the brightest channel, in a box in the middle of the frame, a fifth of its width by a fifth of its height. The suggestion in stops is

```
stops = log2(target ÷ centre level)        target: 57 % for a panel, 30 % for the sky
```

In the screenshot: log2(57 ÷ 69.8) = −0.29, so "lower it by ~0.3 stops". On a raw file, the black and white levels are the ones the camera wrote into it.

</details>

### Histogram

[[img/FlatCheck/Histogram.PNG]]

This tab shows a flat the way Siril's **Histogram** view shows it: stretched so that every shade of grey gets the same number of pixels. On a flat, whose values sit close together, that brings out at full contrast everything that is not perfectly even, even what does not show at all on the normal view. It gives no verdict: it shows the **shape** of what the Structure tab measures.

**THE MASTER AND THE FLATS**, on the left: the master first, marked **MASTER**, then the frames of `flats\`, raw or FITS. Click one to see it. Nothing runs before you click.

Compare the master with the frames. The master is the average of the frames under it. A shape that shows on a frame and is missing from the master came and went (a cloud, a shadow, a flicker) and was lost in the averaging. A shape that shows on both belongs to your setup, and that is what the figures of the Structure tab measure. The master has less noise, so a shared shape looks **clearer** there, not weaker.

**Above the picture**, the views:

- **Mosaic**, the default: the whole raw frame, with the colours not separated, stretched as one layer. It is exactly what Siril shows on a raw file opened the way it opens it by default.
- **RGB**: each colour channel stretched on its own, in its colour. A colour cast that is the same everywhere means nothing; one that **changes** across the frame means one channel has another shape than the others: a light whose colour is not the same everywhere, a coloured light leak.
- **G1**, **B**, **R**, **G2** (in the order of your sensor): one channel, in grey. Useful to see whether a shape is in every channel or only in one.
- **False colours**: Siril's rainbow colours over the picture, from magenta for the lowest level, through blue, cyan, green and yellow, to red for the highest. A band of one colour is a line of equal brightness, so the shape of the vignetting (round, off-centre, square) reads at a glance. Not on the RGB view.

**Zoom**: the mouse wheel zooms around the cursor, dragging moves the picture, a double click switches between the whole picture and 100 %, and the buttons **−**, **+**, **fit** and **100 %** do the same. At 100 % one pixel of the screen is one pixel of the sensor: the picture is not shrunk. On Mosaic, the checkerboard of the coloured pixels then shows, as in Siril.

Under the picture, a few lines say what the view shows, and what the picture cannot tell: **how large** a shape is. Every grey step gets the same number of pixels, however close their values were, so a ripple of 0.5 % and one of 10 % with the same shape look the same. And a perfect flat looks noisy: with nothing else to show, the stretch shows the noise. How large a shape is, the Structure tab's figures say. **How to read the equalised picture**, folded, explains it all again, view by view.

**THE FRAME AND THE CHANNELS**: the frame's size, the order of the colours and where it was read from, and for each channel its range of values and how many of the 256 shades of grey the picture uses.

In the screenshot, the master on Mosaic shows a smooth round glow, brightest in the middle and darkening evenly toward the edges: the vignetting, and nothing else at this size.

<details>
<summary><b>Technical detail:</b> histogram equalisation</summary>

For each channel, FlatCheck counts how many pixels have each value (in 65536 steps between the channel's lowest and highest value, leaving out the pixels at zero). Each pixel then gets the grey

```
grey = 255 × (share of the pixels at or below its value)
```

So the darkest pixel turns black, the brightest white, and each of the 256 greys gets about as many pixels as any other. On a flat with 5 % of vignetting, a ripple of 0.3 % is a third of a grey step on the normal view, and about fifteen steps here. This is what Siril 1.4.4 does for its "Histogram" view, read from its source. On a raw mosaic, Mosaic stretches all the pixels together; RGB and the channel views stretch each of the four positions on its own. False colours turn each of the 256 greys into a colour, from magenta (grey 0) to red (grey 255).

</details>

### Synthetic

[[img/FlatCheck/Synthetic.PNG]]

This tab writes an **ideal flat** from the lens's published profile: a flat that holds only the lens's vignetting, as Adobe or lensfun measured that lens model. There is no light source in it, so neither the sky's dome nor a panel seen at an angle; no colour differences, no dust, no shading of the camera. Then it compares your master with it.

What it is for: no light source gives exactly the lens's vignetting. On the wide-angle lens of the screenshots, at 20 mm f/2.8, the sky gave 0.27 stops in the corner (its dome fills the corners) and a monitor close up 0.78 to 0.85 stops (it is dimmer seen at an angle), while Adobe's profile says 0.66. The synthetic flat is the reference to measure your own flat against. It never becomes your session's master: Siril keeps using the one you photographed.

**At the top**: **reference:**, your master, and **to:**, the file to be written, `pp_flat_stacked_synthetic.fit`, beside the master. Then a paragraph on what the file holds, and **The profiles: where they come from and how they are updated**, folded: where FlatCheck looks for Adobe's profiles, which copy of lensfun it uses, and how to update it.

**The lens and the shot.** FlatCheck fills everything in from your files; check it, and change what is wrong. What you type wins.

1. **lens:** type words of the lens's name to search; every word must appear. The list shows each lens with a chip, **Adobe** or **lensfun**, its name, and the mount (or the camera maker) it is for; for lensfun also the sensor size it was measured on. Under each lens: the focal lengths, apertures and focus distances of its profiles, and how many there are (only when the list has 40 lines or fewer). Click your lens.
2. **focal length (mm):**, **f/** and **crop:** are filled in from the files: the focal length from the master, the aperture from a raw flat, and the crop factor (how much smaller your sensor is than a full-frame one) from lensfun's list of cameras.
3. **sensor:** the usual sensor sizes: **full frame 1.0**, **APS-C 1.5**, **APS-C Canon 1.6**, **APS-H 1.3**, **Micro 4/3 2.0** and **1" 2.7**. The one nearest the crop lights up; press one to put its value in the box, for a camera lensfun does not know.
4. **The notes under the fields** say where the crop came from, how the chosen profile fits your sensor (measured on the same size or on another, and how far beyond its own corner your corner falls), and what was read from the raw file. A yellow warning appears when the focal length or the aperture is far from every profile of the lens: FlatCheck then uses the nearest profile, and says so.
5. **Write synthetic flat** writes the file (it asks before replacing one), shows how dark it is, and compares your master with it, by itself.
6. **Compare with the master** does the comparison alone, for a synthetic flat written earlier.

In the screenshot, the raw file names the lens only by a number, 139, which several lenses share. With the focal range the raw also gives (11-20 mm f/2.8) it matches four profiles of the lens, two from Adobe and two from lensfun, and the list is narrowed to them: "choose yours". For this lens the choice does not matter: its two names are the same lens, the newer one in a new body, and Adobe's two profiles have the same figures.

**After writing:**

- **Synthetic flat saved:** where the file went.
- **DEPTH OF THE VIGNETTING WRITTEN**: how dark the synthetic flat is at four points (the corner, the middle of the long edge, the middle of the short edge, and halfway to the corner), in percent of the centre and in stops, each with a note.
- **THE MASTER AGAINST THE SYNTHETIC FLAT**: a verdict for the difference, the worse of its shape and its depth, and a table with three columns: your master, the synthetic flat and the difference. Its rows are the vignetting (in the difference column: how much darker your master is, in stops, with its verdict), the offset of the brightest point, the local spot and the five tests.
- **MAP: master / synthetic**, with its **scale:**: the shape of the difference.

Two correct flats of the same lens give PERFECT and 0.00 stops. A difference under 0.26 stops (up to ACCEPTABLE) cannot be told apart from the uncertainty of the profile itself.

<details>
<summary><b>Technical detail:</b> the profiles and the model</summary>

Both sources describe the vignetting with the same kind of formula, a brightness that falls with the distance r from the centre:

```
V(r) = 1 + a1·r² + a2·r⁴ + a3·r⁶
```

- **Adobe** (`.lcp` files): r is the distance on the sensor, in millimetres, divided by the focal length. There is one file per lens and mount, with a profile for each focal length, aperture and focus distance Adobe measured.
- **lensfun**: r is measured in half-diagonals of a full-frame sensor, divided by the crop of the camera the profile was measured on. That is why lensfun needs your crop.

FlatCheck takes the nearest profile, not a blend: the nearest focal length, then the nearest aperture in stops, then the farthest focus distance. A profile measured on another sensor size is converted through millimetres. It holds up to the corner of the sensor it was measured on; past it, the formula goes beyond what was measured, and more than 10 % past it the note says your corner is FAR beyond. The file written is in floating point, at your master's size, with your master's header (so Siril reads it as a colour mosaic), and 1.0 at the centre.

</details>

### Split

[[img/FlatCheck/Split.PNG]]

This tab is for flats taken in groups, with the camera turned between the groups: for example 15 + 15 with a turn of 180 degrees, or 4 × 10 with turns of 90 degrees, as in the screenshot. Turning the camera cancels part of the uneven light in the master. The Split tab shows what it cancelled and what it did not: it has Siril make a master of each group, and puts them beside the master of all.

It takes time and disk space, so it never runs by itself.

- The text at the top says what it does.
- **40 frames in flats/ -> 4 x 10**: how the frames will be shared. The groups follow the order of the file names, so they match the groups you shot, in the order you shot them.
- **Disk space**: what will be copied, what Siril will write, and the free space on the disk. In the screenshot: 2.6 GB copied and about 17.3 GB written by Siril, about 19.9 GB in all, with 91.0 GB free. The time depends on Siril and on the computer: 40 flats in 4 parts took about 3 minutes of Siril on the test computer.
- **parts:** **2 parts** or **4 parts**. The number of frames must divide exactly; otherwise the tab says why it cannot start.
- **script:** the same list as for **Run in Siril**.
- **Start Split** starts it.

For each group FlatCheck builds a temporary session in `%TEMP%\FlatCheck\split-<date-time>\`: the folders the script reads (such as `biases\`), whole; at most two lights (enough for the script to run to its end; the lights do not count for the flat), and that group's flats. It runs the script in each, one after the other, with the progress, Siril's messages and a **Stop** button on the tab. Then it measures each group's master and the master of all, exactly as the Structure tab does.

**The result:**

- **THE PARTS AGAINST THE WHOLE**: a table with one column per part, one for the whole and one for the profile. Its rows are the five tests, each with its verdict; how dark the corners are, in stops; one row per lens profile, with each column's difference from it and its verdict; and, on the last row, each column's verdict. **reference profile:** names the profile every column is judged against: the one that gives the whole's verdict, so that all the columns speak of the same profile.
- **THE RESIDUAL MAPS**: the maps of the parts and of the whole, side by side, with a **scale:** you choose.

How to read it: what is large on the parts and small on the whole is what the turning cancelled. Turning by 180 degrees cancels a slope of light from one side; turning by 90 degrees also cancels a saddle. What the parts share with the whole belongs to the camera, or is the same all round, and no turning removes it: if the depth against the profile is off on every part, turning the camera cannot fix it; the light itself must change (a real diffuser, a panel farther away). A part has fewer frames, so more noise: the finest figures (the worst spot) come out larger on the parts without meaning a defect.

FlatCheck saves two files in the session folder, replacing older ones without asking: `Split result.txt`, the table and what it means, and `flatcheck-split.png`, the maps of the parts and the whole side by side, on one colour scale. Nothing else in your session is touched. The temporary folder is deleted at the end, and on **Stop**. After a failure (Siril stopped with an error, or left no master) it is kept, with its path on the tab, so you can see what went wrong. If you close FlatCheck or choose another folder during a split, it asks first, then stops Siril and deletes the temporary folder.

## The files FlatCheck writes

| File | Where | When | What it holds |
| --- | --- | --- | --- |
| `Test result.txt` | the session folder | each time the Structure tab measures the master | the Structure report: the same text the console version prints |
| `flatcheck.png` | the session folder | at the same time | the residual map, on the automatic scale |
| `flatcheck.json` | the session folder | when you change **I didn't use any filters on my lens**, **My lens** or **Sky flat** | those three choices, for this folder |
| `pp_flat_stacked_synthetic.fit` | beside the master | when you press **Write synthetic flat** | the synthetic flat |
| `Split result.txt` | the session folder | after a split | the split's table, and what it means |
| `flatcheck-split.png` | the session folder | after a split | the residual maps of the parts and the whole, side by side |

The file names are the same in both languages. An older version wrote some of these files under Romanian names (`Rezultat testare.txt`, `Rezultat split.txt`, `..._sintetic.fit`); FlatCheck no longer recognises them, so rename them to the English names if you want to keep using them.

FlatCheck also keeps:

- **a log** of what it did, for the day something goes wrong: `log\FlatCheck.Wpf.log` next to the program, or in `%LOCALAPPDATA%\FlatCheck\log` when the program's folder cannot be written. It holds at most five files of 1 MB.
- **temporary folders** in `%TEMP%\FlatCheck\`, for a Siril run and for a split, deleted when they end.

## When to take new flats

A master flat stays good as long as nothing changes in front of the sensor. Take new flats after:

- cleaning the sensor;
- changing the aperture;
- changing a filter, or a ring on the lens;
- a serious knock to the lens.

A master does **not** go stale with time, with the camera turned toward another part of the sky, from one session to the next, with the temperature, or with the ISO of the lights.

A dust shadow is a special case: it is right in a flat for the same night, and wrong in a flat kept for later nights (see **local spots** on the [Structure](#structure) tab).

## When something goes wrong

| What you see | What to do |
| --- | --- |
| "The folder does not exist" | The folder is gone, or its drive is not connected. Choose another folder. |
| "No preprocessing script has been run" | Siril's script has not run in this folder yet, or you chose another folder than the night's. Run the script, with **Run in Siril** on the card or from Siril, then choose the folder again. |
| "The flat master is missing" | Siril's script did not leave `pp_flat_stacked.fit` in `masters\` or in `process\`. Run it again, and read its log if it stops. |
| "The folder could not be read" | A subfolder cannot be opened: check its permissions, or reconnect its drive. The log has the details. |
| A yellow line on the Structure tab: "There are TWO flat masters in this folder" | Siril's script ran twice, and left a master in `masters\` and another in `process\`. FlatCheck measured the newer one. If that is not the one you want, delete or rename the other, and choose the folder again. |
| A red paragraph on the Structure tab: "Adobe's lens profiles were not found on this computer." | Install the free Adobe DNG Converter (the link is in the paragraph), or Lightroom Classic, Lightroom or Camera Raw, and start FlatCheck again: see [Installing Adobe's lens profiles](#installing-adobes-lens-profiles). |
| The list of profiles says the lensfun folder "could not be read" | The `lensfun` folder beside FlatCheck cannot be read (a permission). Fix it and start FlatCheck again. |
| `cannot load LibRaw: most likely Microsoft's Visual C++ runtime is missing or too old, ...` | Install Microsoft's Visual C++ runtime from <https://aka.ms/vc14/vc_redist.x64.exe> and start FlatCheck again. FITS files are read without it. |
| End to end: "Nothing to run the end-to-end test on" | There is no `pp_light_*.fit` in `process\`: the lights were not calibrated in this folder, or they were deleted to make room. |
| End to end: NOT APPLICABLE | The field is too wide (over about 40 degrees): there the sky and the vignetting have the same shape. It is not an error: judge the flat on the Structure tab. |
| End to end: UNDETERMINED | The card says why: fewer than 5 frames, a mean too uncertain, or a figure that follows the sky. Judge the flat on the Structure tab. Next time, more frames, a narrower field or a target higher in the sky help. |
| Exposure: "No camera raw file in ..." | `flats\` holds no camera raw file. Keep the camera's own files there after Siril has used them. |
| Exposure: "THE FILE DOES NOT LOOK LIKE A RAW FLAT" | The file was calibrated, or opened in Siril and saved, which mixes the colours. Use the camera's raw file. If you need a FITS, make it with Siril's **Conversion** tab, not with Open and Save. |
| Split: "... frames do not divide exactly by ..." | Choose the other number of parts, or check `flats\`: each group must have the same number of frames. |
| **Run in Siril** or **Start Split** stays grey | The card or the tab says why: `siril-cli.exe` not found (install Siril), no script in Siril's settings, or a folder the script needs is missing or empty. |

**To report a problem**, attach the whole `log` folder (see [The files FlatCheck writes](#the-files-flatcheck-writes)): it holds what is needed to see what happened. It holds the paths of your files and the figures measured on them, not the images.

## Words used in FlatCheck

- **ADU**: the unit of the numbers the camera writes for each pixel.
- **Adobe profile**, **lensfun profile**: a measurement of how a lens model darkens toward the corners, at each focal length, aperture and focus distance. Adobe measures the lenses itself; lensfun is a free database made by volunteers, which FlatCheck carries with it.
- **Background extraction**: Siril's tool that takes a smooth glow, such as light pollution, out of a stacked image.
- **Bias**: a frame with the shortest exposure and no light reaching the sensor. It holds the offset and the noise the sensor adds when it reads a frame.
- **Calibrated**: corrected by Siril with the biases (or the darks) and the flat. Siril's calibrated files start with `pp_`.
- **Colour mosaic** (CFA, Bayer pattern): the red, green and blue filters over the sensor's pixels, in squares of 2 × 2 with two greens. A raw file keeps the mosaic; **debayering** turns it into a colour image.
- **Crop factor**: how much smaller the sensor is than a full-frame one (36 × 24 mm): about 1.5 for most APS-C cameras, 1.6 for Canon's.
- **Dark**: a frame with the same exposure, ISO and temperature as the lights, with no light reaching the sensor.
- **Diffuser**: a sheet that spreads the light evenly in front of the lens: opal acrylic, PTFE, a thick stack of white paper.
- **Dust shadow**: a small darker spot or ring, made by a speck of dust on the sensor or on a filter.
- **Flat**: a photo of an evenly lit surface, taken with the same lens, focus and aperture as the lights. Siril divides the lights by it, to take out the vignetting and the dust shadows.
- **Flat-dark**: a dark frame with the exposure of the flats, which takes their offset out. Siril's scripts often use the biases for it.
- **Light (light frame)**: a frame of the sky, one of those you stack.
- **Light leak**: light that reaches the sensor another way than through the lens: the viewfinder, the lens mount.
- **Master flat**: the flats stacked into one by Siril, `pp_flat_stacked.fit`. It is less noisy than any single flat.
- **Offset**: a small level every pixel gets, even with no light at all. Calibration takes it out.
- **Panel flat**, **sky flat**: a flat taken on a lit panel (a tablet, a monitor, a light box), or on the twilight sky.
- **Radial**: the same in every direction from the centre, like the rings on water. Vignetting is radial.
- **Registered (aligned)**: moved by Siril so that the stars line up from one frame to the next. Siril's registered files start with `r_`.
- **Residual**: what is left of the flat once the usual vignetting is taken out.
- **Saturation** (white level): the highest value the sensor can record. A pixel there is burnt: its real brightness is lost.
- **Siril**: the free program that calibrates and stacks astrophotos (<https://siril.org>). Its **scripts** do the whole preprocessing in one go; `siril-cli.exe` runs them without opening Siril's window.
- **Stop**: the photographer's unit of light. One stop more is twice the light (or the exposure time), one stop less is half. A corner 0.69 stops darker than the centre gets 62 % of its light.
- **Stretch**: brightening an image to bring out faint things. A hard stretch also brings out any error of the flat.
- **Tilt** (gradient): a frame brighter on one side than on the other.
- **Vignetting**: the darkening of the frame toward its corners, which every lens has.

## The console version

FlatCheck also has a console version, `flatcheck.exe`. It answers one question per run and prints the same reports. It has a few things the window does not: it compares any two flats (`--against`), lists the lenses that have a profile (`--lenses`), takes the field when the files do not give it (`--fov`) and the black and white levels when they are guessed wrong (`--sat`, `--black`), and it ends with an exit code that follows the verdict, for scripts. It is not part of the Astro Darkroom zip, but can be built from the source; its options are in the [FlatCheck README](https://github.com/tcarean/AstroDarkroom/blob/main/FlatCheck/README.md).
