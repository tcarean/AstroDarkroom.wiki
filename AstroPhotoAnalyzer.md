This page is the user manual of **AstroPhotoAnalyzer**, one of the tools of the Astro Darkroom suite. It explains in plain words what the program does, what it needs, and what each of its tabs shows.

An astrophoto that looks good on screen can disappoint on paper. A screen's black goes down to almost nothing; a paper's black is only as deep as its ink, and every tone darker than it prints as the same flat black. The sky of an astrophoto sits right in that zone, so a background that looks fine on the monitor can come out on paper as a black patch with no shades in it. Colours behave the same way: some of the colours a screen shows, a paper cannot print.

AstroPhotoAnalyzer checks a finished image before you send it to print. It answers, in the order you make the decisions:

- Which file should I send to the lab: a TIFF or a JPEG, 8 or 16 bits?
- Will the dark sky and the dust clouds keep their shades on paper? If not, how much should I lift the background?
- Does the sky have a colour cast? Are the corners and the edges even?
- How large can I print the image before the stars stop looking like points?
- Did I denoise too much, or too little, for a print?
- How would the paper change the colours and the tones of the image?

Every recommendation comes with the figure it measured and the limit it compared it with. AstroPhotoAnalyzer only measures and recommends: it never changes the image you open. It writes a new image only when you ask for one: with a suggested contrast curve, with the colours fitted to the paper, or cut to the proportions of a frame you already have. You make the file for the lab yourself, in Siril or in your editor.

The screenshots show a wide-field Milky Way image of 5837 x 3867 pixels (23 megapixels), checked for a baryta fine-art paper whose ICC profile gives a Dmax of 2.43. Those of the Curves Editing and Crop with aspect ratio tabs and of the Dust / sky map window were taken on other versions of the same picture, so their figures differ a little from the others.

> **In short.** Start AstroPhotoAnalyzer and open the stretched TIFF, PNG or FITS you would send to print. If you know the paper the lab will print on, press **From ICC profile...** and choose that paper's profile: the analysis runs again with the paper's real black, and the Colours for paper and Soft proof tabs come to life. Then read the **Report** tab from the top: six sections, in the order you make the decisions, each with a coloured verdict. The second section matters most: will the background survive on paper?

> **How to read this manual.** The main text needs no special knowledge. Here and there you will find a folded block marked **Technical detail**. Click it to open it: it shows how a figure is worked out, sometimes with a formula. You can skip every one of them; you do not need them to use AstroPhotoAnalyzer. The words the program uses are explained at the end, in [Words used in AstroPhotoAnalyzer](#words-used-in-astrophotoanalyzer). The labels quoted here are the English ones; in Romanian the window says the same things.

## Contents

1. [Before you start](#before-you-start)
2. [The image you open](#the-image-you-open)
3. [Opening an image](#opening-an-image)
4. [The top bar](#the-top-bar)
5. [The parameters](#the-parameters)
6. [Reading the figures](#reading-the-figures)
7. [The tabs](#the-tabs): [Report](#report), [Tones](#tones), [Export](#export), [Resolution](#resolution), [Colour](#colour), [Curves Editing](#curves-editing), [Colours for paper](#colours-for-paper), [Soft proof](#soft-proof), [Crop with aspect ratio](#crop-with-aspect-ratio)
8. [From Siril to the lab](#from-siril-to-the-lab)
9. [The files AstroPhotoAnalyzer writes](#the-files-astrophotoanalyzer-writes)
10. [When something goes wrong](#when-something-goes-wrong)
11. [Words used in AstroPhotoAnalyzer](#words-used-in-astrophotoanalyzer)
12. [The console version](#the-console-version)

## Before you start

### What you need

- **Windows 10 or 11, 64-bit.**
- **The Astro Darkroom suite.** Download the zip from the [latest release](https://github.com/tcarean/AstroDarkroom/releases/latest), unzip it into any folder and start `AstroDarkroom.exe`. There is nothing to install. The programs are not signed, so the first time you start them Windows SmartScreen may ask whether to run them.
- **Your finished image**: stretched and edited, as you would send it to print (see [The image you open](#the-image-you-open)). You do not need Siril to run AstroPhotoAnalyzer.
- **Optional, but recommended: the ICC profile of the paper** on the printer that will print it, which a lab usually publishes for download (see [The paper's ICC profile](#the-papers-icc-profile)). Without it, AstroPhotoAnalyzer uses a typical black for the kind of paper you choose, and the [Colours for paper](#colours-for-paper) and [Soft proof](#soft-proof) tabs stay empty.
- **Optional: the plate-solved FITS** the image came from, for a wide Milky Way frame (see [The sky coordinates (WCS)](#the-sky-coordinates-wcs)).

### Starting AstroPhotoAnalyzer

- **From the launcher:** press **Open** on AstroPhotoAnalyzer's row in `AstroDarkroom.exe`. AstroPhotoAnalyzer opens in the launcher's language, English or Romanian.
- **On its own:** start `AstroPhotoAnalyzer.Wpf.exe` from the suite's folder. It speaks English. For Romanian, start it with `--lang ro`, for example from a shortcut whose target ends in `AstroPhotoAnalyzer.Wpf.exe --lang ro`. You can also give it the image, and it analyses that image right away:

```
AstroPhotoAnalyzer.Wpf.exe "D:\Astro\MySessionFolder\result.tif" --lang ro
```

The window opens maximised.

## The image you open

AstroPhotoAnalyzer opens one image at a time: the finished image, the one you would send to print. There is no folder to lay out.

- **It must be stretched.** A stack straight out of Siril, before its stretch, is "linear": it looks almost black, and its sky sits near zero. AstroPhotoAnalyzer refuses it with a message instead of measuring it wrong. Stretch it first, then analyse the result. The sky of a stretched image usually sits between 0.08 and 0.25 of the scale; under 0.02 the program stops.
- **The formats:** TIFF (`.tif`, `.tiff`), PNG (`.png`), FITS (`.fit`, `.fits`, `.fts`) and JPEG (`.jpg`, `.jpeg`), in colour or in black and white. The file's extension decides how it is read.
- **The best file to open** is the full-size version, not one resized for the web, and the 16-bit one if you have it: the [Export](#export) tab can then say whether going down to 8 bits loses anything you would see.
- **The colours are read as sRGB**, the usual colour space of screens and labs. An ICC profile inside the file is named in the report, not applied. Export with the sRGB profile inside the file, so that the program and the lab read the colours the same way; the Warnings section of the report says when the file has no profile, or another one.

### The sky coordinates (WCS)

Optional. In a wide Milky Way frame, AstroPhotoAnalyzer can find the dark clouds by name, from a catalogue of dark nebulae (Lynds' catalogue, which comes with the program). For that it must know where on the sky each pixel is: the **sky coordinates**, or **WCS**, that Siril writes into a FITS when you plate-solve it (in Siril: *Image Information > Plate solving*).

- A plate-solved **FITS** carries them: open it, and they are used.
- A **TIFF or PNG** exported from Siril does not. The stack it came from does: write that FITS's path in the **Sky coordinates (WCS) from a FITS, same size** field, on the left, before you press **Analyse**.
- That FITS must have **exactly the width and the height of the image**. If you cropped or resized the image after the stack, the clouds would no longer fall where they should, and the program refuses the FITS.

Without the coordinates nothing is missing from the report: the dust is found by its darkness alone, and the [Tones](#tones) tab says so in a red line. The coordinates change how the dust is found only on a wide frame with the band of the Milky Way and plain sky beside it; on a narrower frame, a nebula or a galaxy, the dust is found by its darkness even with them, and they only add the names of the catalogued clouds in the frame.

### The paper's ICC profile

Optional, but it makes the check exact. The **ICC profile** of a printer and a paper is a small file (`.icc` or `.icm`) that describes which colours and tones that printer prints on that paper. A lab usually publishes one for each paper it offers: download the one for the paper you will use. The same paper on another printer has another black, so the profile of the pair is the one that counts.

AstroPhotoAnalyzer reads from it how black the paper can print, its **Dmax** (see [Reading the figures](#reading-the-figures)), and uses it for the [Colours for paper](#colours-for-paper) and [Soft proof](#soft-proof) tabs. You can install the profile in Windows (right-click the file, **Install Profile**) or keep the file anywhere: the **From ICC profile...** window lists the installed ones and opens any other file (see [The parameters](#the-parameters)). The profile you chose is remembered for the next start.

## Opening an image

1. **Start AstroPhotoAnalyzer.** A window asks you for the image right away: "Choose the finished image". If you close it without choosing, the program shows "Open a finished image" and an **Open image...** button.
2. **Choose the file.**
3. **Wait.** The analysis starts by itself. A dark screen over the right side says "Analysing..." and which part it is measuring: reading, file, tones, dust, noise, background, stars, quantization, JPEG and report.
4. **Read the results.** When the analysis ends, nine tabs appear: Report, Tones, Export, Resolution, Colour, Curves Editing, Colours for paper, Soft proof and Crop with aspect ratio. Start with **Report**.

Curves Editing, Colours for paper and Soft proof need more computing, so they are filled a moment later, in the background, while you read the first ones. Until then they say "computing the curves...", "fitting the colours to the paper..." and "computing the soft proof...".

Good to know:

- The parameters on the left apply to the **next** analysis: after changing one, press **Analyse**.
- Choosing an ICC profile (**Use**) or dropping it (**Clear**) runs the analysis again by itself.
- **Open image...** in the top bar opens another image; the parameters on the left stay as they are.
- When the image cannot be analysed, a red card says "The analysis failed" and gives the reason (see [When something goes wrong](#when-something-goes-wrong)).

## The top bar

The top bar is the same on every tab; you can see it at the top of every screenshot below.

- **On the left**: the program's name and version, and the copyright.
- **In the middle**: under **IMAGE**, the file you opened. Under **ICC PROFILE**, the paper's profile in use with its Dmax, for example "Dmax 2.43 (the black at L\* 3.4 against the paper white)", and a **Clear** button that stops using it: the Dmax of what you print on comes back, and the analysis runs again. Without a profile the line says "(none: the Dmax of what you print on)". In red, it says that the profile chosen last time can no longer be read, because its file was moved or deleted: choose it again, or press **Clear**.
- **On the right**: the buttons.
  - **Open image...** opens another image.
  - **Save the report...** writes the whole report as text, into `Report.txt` beside the image unless you choose another place. Under the buttons a line then says where it wrote it, "report saved: ...", or, in red, why it could not (a file another program holds open, a folder that cannot be written).
  - **Help**, or the F1 key, opens this manual in your browser at the section of the tab you are on. Before an image is analysed, and while it is being analysed, it opens at [Opening an image](#opening-an-image); on the red "The analysis failed" card, at [When something goes wrong](#when-something-goes-wrong).
  - **About** shows the version, the licence and the parts AstroPhotoAnalyzer uses from others.

## The parameters

The **PARAMETERS** card on the left holds what the analysis needs to know about the print. Leave the fields as they are unless you know better; hover over a field for a short explanation. Write numbers with a decimal point (`1.5`, not `1,5`), whatever the language of Windows. The parameters apply to the next analysis: press **Analyse** after changing one.

- **What you print on**: the kind of paper: `baryta` (Dmax 2.4), `canvas` (1.5) or `acrilic`, a photo print under acrylic (2.2). Choosing one writes its Dmax into the next field.
- **How black it can print (Dmax; can be changed)**: the Dmax the analysis uses. Type your own paper's over it if you know it; emptied, it means the medium's again.
- **From ICC profile...**, beside it, reads the Dmax from the paper's ICC profile, the most exact way. A window lists the printer profiles installed in Windows, each with the Dmax it gives, and **Choose file...** adds a profile from anywhere. Select one and press **Use**, or double-click it: its Dmax goes into the field, its name into the top bar, and the analysis runs again. A profile that cannot be used shows why instead of a Dmax, for example a screen's profile, which is not a printer's. Typing another Dmax, or choosing what you print on, stops using the profile.
- **Viewing distance, m (empty = by size)**: from how many metres the print will be seen. Give it when you know where the print will hang, in a hallway, an office or over a sofa: only then can the program recommend a size. Empty, each size is judged from its usual distance, 1.5 x its diagonal, and no size is recommended (see [Resolution](#resolution)).
- **Widths to try, cm**: the print widths the size table tries, `50, 60, 70, 80, 90, 100` by default, separated by commas or spaces.
- **Print proportions, e.g. 50:35 (empty = as the image)**: width to height. Leave it empty for a fine-art lab that prints any size: nothing is cut. Fill it in only for a lab with fixed formats (20x30, 35x50, 50x70...): the report then says how much is cut, and from which side, so that you decide what stays in the frame, not the lab.
- **Extra target background to try (0..1, empty = none)**: one more row in the background simulation of the [Tones](#tones) tab, besides its usual 0.05 to 0.20, for example the level you plan to stretch to. Its row is marked "(given)". It does not change the recommendation.
- **Sky coordinates (WCS) from a FITS, same size**: the path of the plate-solved FITS whose coordinates the image should use (see [The sky coordinates (WCS)](#the-sky-coordinates-wcs)). Empty: the image's own, when it is a plate-solved FITS.
- **Passepartout, cm** and **Frame, cm**: the width of the passepartout, the board between the image and the frame, and of the frame's moulding seen from the front, on each side; 7 and 3 cm by default. They only add up to the outer size of the framed picture in the size table. The framers' rule: a passepartout of 10 to 15 % of the image's width, and at least twice the frame's width, under which the frame crowds the image; the program refuses a narrower one. 0 means no passepartout.
- **Analyse** runs the analysis with these values.

## Reading the figures

AstroPhotoAnalyzer's figures use a few scales. Five things to know before the tabs:

- **Levels.** How bright a pixel is, on one of two scales. **0 to 1** is the scale Siril shows: the background level of 0.127 in the screenshots. **0 to 255** is the scale of an 8-bit file and of most histograms: the channel means and the colour of the sky are given on it. To go from one to the other, multiply or divide by 255.
- **L\*** (say "L star") is lightness as the eye sees it, from 0 (black) to 100 (white): equal steps of L\* look like equal steps of grey. The print is judged on this scale, because a paper's limits are known on it. Going from a level to an L\* is not a simple proportion, which is why the [Tones](#tones) tab has a table of both.
- **Paper black and Dmax.** The darkest tone a paper can print is its **paper black**, and the paper's **Dmax** says how deep it is: the higher the Dmax, the deeper the black. Baryta paper (Dmax 2.4) prints down to L\* 3.6, a photo print under acrylic (2.2) down to L\* 5.7, canvas (1.5) only down to L\* 20.7. Everything darker in the file prints as the same black.
- **L\* 15.** Under L\* 15 the paper still prints the tones apart, but in ordinary room light the eye can hardly tell them apart. A sky under L\* 15 looks almost black on the wall, however deep the paper's black. It is a rule of thumb, not a measurement: a test print seen in the room where it will hang says more.
- **The sky and the dust, in patches.** The program does not judge single pixels. It divides the image into squares of 32 x 32 pixels, **patches**, about what the eye takes in at one spot of the paper, and sorts them into five kinds: the **dust** (the dark clouds and dark lanes), the **sky** (the plain background), and three brighter kinds, up to the **peaks**, the brightest. The **sky's L\*** is that of a middle sky patch; the **dust's L\*** that of the darkest large area. These two decide whether the background survives on paper.

Every recommendation ends with a verdict:

- **green OK**: fine;
- **amber CAUTION**: something to look at, and the line says what to do;
- **red PROBLEM**: as it is, the image would print wrong.

Under each recommendation a **because:** line gives the figure measured and the limit it was compared with.

<details>
<summary><b>Technical detail:</b> how the levels, the L* and the Dmax are related</summary>

A pixel's level is first turned into the light it stands for (the standard sRGB conversion, which undoes the curve an sRGB file carries), then into L\*:

```
L* = 116 × Y^(1/3) − 16          Y = the light, 0..1; for Y under 0.008856: L* = 903.3 × Y
```

The paper's black reflects 10^−Dmax of the light the paper's white reflects, so its L\*, counted against the paper's white, is:

```
paper black = L* of Y = 10^−Dmax
Dmax 2.4 → Y = 0.0040 → L* 3.6        Dmax 2.2 → L* 5.7        Dmax 1.5 → L* 20.7
```

On a grey (R = G = B), L\* 15 is level 0.148 on the 0..1 scale, 37.7 on the 0..255 scale, and the baryta black, L\* 3.6, is level 12.9 of 0..255. On a colour, the same level gives another L\* by its hue: a blue sky is darker to the eye than its levels suggest.

</details>

## The tabs

| Tab | What it tells you |
| --- | --- |
| [Report](#report) | The decisions, in the order you make them, each with its verdict and its "because". |
| [Tones](#tones) | Whether the background survives on paper, and at what level it would. |
| [Export](#export) | Which file to send: TIFF or JPEG, 8 or 16 bits. |
| [Resolution](#resolution) | How sharp the stars are, and how large you can print. |
| [Colour](#colour) | The colour of the sky, and the corners and the edges against it. |
| [Curves Editing](#curves-editing) | Suggested contrast curves, to look at and to save. |
| [Colours for paper](#colours-for-paper) | The colours the paper cannot print, brought within its reach, beside the image as it is. |
| [Soft proof](#soft-proof) | What the paper would do to the image. |
| [Crop with aspect ratio](#crop-with-aspect-ratio) | The image cut to the proportions of a frame you already have, to save as a new file. |

### Report

Read this tab first. It holds every decision of the analysis in six sections, in the order you make them. Each section has its verdict on the right, and each recommendation a mark: `-` for OK, `!` for a caution, `!!` for a problem, with its **because:** line under it, in small grey letters.

[[img/AstroPhotoAnalyzer/Report.PNG]]

At the top, the **overall verdict**: the most serious of the sections' verdicts. Then:

1. **The format to send.** Which file to give the lab: an 8-bit TIFF with LZW compression, which loses nothing, with its size; and, if the lab takes only JPEG, the quality and the setting to use. It also says whether visible steps (banding) could appear in a smooth sky at 8 bits. The figures behind it are on the [Export](#export) tab.
2. **The background and the paper.** The main question: do the dust and the sky stay above the paper's black, and is the sky at L\* 15 or above? When they are not, it says what background level to stretch to instead, for example "Redo the stretch from the linear data up to a background of 0.15". When the image is brighter than it needs to be, it says how low you could go. The figures are on the [Tones](#tones) tab.
3. **The background colour and the frame's edges.** Whether the sky is neutral or has a cast to remove before printing, and which corners or edges differ from the rest of the sky, each with what to do about it. The figures are on the [Colour](#colour) tab.
4. **The size of the print.** The size recommended for the viewing distance you gave or, without a distance, up to which width the image looks equally sharp; the crop that the proportions you asked for need; corners softer than the centre. The figures are on the [Resolution](#resolution) tab.
5. **Denoise for the print version.** Whether the noise left in the sky suits a print. A little noise is good on paper: it hides the steps between neighbouring tones. Under 0.5 levels (of 0..255) too little is left, and smooth gradients may show steps; 0.8 to 1.5 levels is just right; over 2 levels it shows on screen at 100 %, though not on paper at the sizes of the table.
6. **Warnings.** What the file itself says: no colour profile inside it, a profile other than sRGB, a 16-bit file that holds only 8 bits, a note from reading the file. With nothing to say, it is just OK.

In the screenshot, the format is OK: an 8-bit TIFF of 31.3 MB, or a JPEG at quality 100. The background is a caution: the dust stays above the paper's black, but the sky is under L\* 15, and the program asks for the stretch to be redone up to a background of 0.15. The colour section finds the sky neutral, but three zones of the frame with a colour of their own. The size section, with no viewing distance given, says the stars look like small discs at every size. The denoise is OK.

Under the sections, **Show the text report (what is saved in Report.txt)** unfolds the whole report as text: first the file's facts (format, bits, pixels, compression, size, ICC profile), the paper and the viewing distance; then the same six sections; then six appendices, A to F, with the tables behind the decisions: the tones, the background simulation, the export, the resolution and the sizes, the background colour, and the parameters as used. **Save the report...**, in the top bar, saves exactly that text.

### Tones

This tab answers the question of the report's second section: does the background survive on paper? It is the longest tab; the two screenshots show its top and its middle.

[[img/AstroPhotoAnalyzer/Tones1.PNG]]

**The histogram** at the top shows how many of the pixels sit at each L\*, from 0 to 100. Two lines cross it:

- the **red line** is the paper's black: everything left of it comes out on paper as the same black;
- the **dashed yellow line** is L\* 15: left of it the paper still prints the tones apart, but the eye, in ordinary room light, almost does not.

On an astrophoto most pixels are sky, so the tall peak is the sky. In the screenshot it sits left of the yellow line: the sky is too dark for the eye on paper.

**TONES** lists the figures of the image as it is, each with a line saying what it means:

- **Channel means (0..255)**: how bright each channel is on average. As the sky fills most of the frame, they say how high the sky sits.
- **Under level 32 / 64**: how much of the image is darker than levels 32 and 64, to compare with what you see on Siril's histogram. A landmark only.
- **Background level (green channel)**: how high the sky sits, on the 0..1 scale: the middle value of the green channel (in a black-and-white image, of the only channel). The simulation below starts from it.
- **Median L\* (the sky)**: the sky's lightness, as the eye sees it.
- **Under paper black (L\* 3.4, Dmax 2.43)**: the share of the pixels darker than the paper's black. A measure of the image, not the verdict: the verdict is given on the dust and the sky.
- **Under L\* 15 (the eye barely tells apart)**: the share of the pixels under L\* 15, those under the paper's black included. A large share means a sky that will look like one even patch.
- **Over L\* 50**: the share of the pixels lighter than middle grey: stars, a galaxy's core, bright nebulae.
- **Landmarks on the green channel (0..255)**: the level under which a given share of the green pixels lies: p50, half of them, is the sky; p0.1 the deepest black that counts; p99.9 and p100 the brightest stars. p100 = 255 means burnt-out pixels.

[[img/AstroPhotoAnalyzer/Tones2.PNG]]

**BACKGROUND SIMULATION (what happens if you move the background)** is the heart of the tab. On a small copy of the image, the program moves the background to each level from 0.05 to 0.20 with a simple curve, and measures the dust and the sky again each time. Each row is one such level; the "as is" row is the image as it is, at its own level, among the others. The columns:

- **target background**: the level the background is moved to;
- **gamma**: the strength of the curve that gets it there; 1.000 changes nothing, under 1 lifts, over 1 lowers;
- **L\* dust** and **L\* sky**: where the dust and the sky end up;
- **pure black**: the share of the patches darker than the paper's black, which would print as flat black;
- **L\* < 15** and **L\* > 50**: the share of the pixels under L\* 15 and over L\* 50. Lifted too high, the sky washes into grey: watch the **L\* > 50** column grow;
- at the end of the row, **print-safe** when the dust stays at or above the paper's black and the sky reaches L\* 15; **sky under L\* 15** when the dust is safe, but the sky is still too dark for the eye.

The row marked `*` is the **recommended** one: the lowest print-safe level. Redo the stretch from the linear data, in Siril, so that the background lands at about that level, then analyse the new image. In the screenshot the background is 0.127: the dust sits at L\* 3.9, above the paper's black, L\* 3.4, but the sky is at L\* 12.2, under L\* 15, so the row is marked **sky under L\* 15**. At 0.15, the recommended row, the sky reaches L\* 15.0 and the dust is at 5.3.

Above the table, the **Show intervals** list adds, in brackets beside **L\* dust** and **L\* sky**, the interval the patches of that kind lie in, on every row:

- **None**, the choice at every start, shows the table without them;
- **The middle half** leaves out the darkest quarter and the lightest quarter of the patches;
- **Without 10 % at each end** leaves out the darkest tenth and the lightest tenth.

In the screenshot **The middle half** is chosen, and the as-is row reads `3.9 (3.9 - 8.6)` for the dust and `12.2 (11.3 - 13.6)` for the sky: the dust's figure is L\* 3.9, and the middle half of the dust patches lies between 3.9 and 8.6; the sky's is 12.2, with the middle half of the sky patches between 11.3 and 13.6. The whole spread, from the darkest patch to the lightest, is not offered, because a single patch would decide each end of it.

The intervals change nothing: the marks, the recommended row and the report read the figure before the brackets, and a note under the table says so. They show how wide each kind is around its figure. The two intervals can touch or overlap: a patch is dust because it is darker than what is around it, not because it is under a fixed level, and the sky is not equally light across the frame.

On some images the dust's figure does not come from the dust patches but from the darkest part of the sky, for instance when the dust patches are too few to count. The brackets still show the dust patches, so the figure can fall outside them; the note under the table then says where the figure comes from, and why. With an interval shown the rows are wider: if the end of a row is cut off, maximise the window.

Under the table:

- with an interval shown, the note about the brackets;
- the **exact level** at which the dust reaches the paper's black, and the same at a Dmax 0.1 lower and 0.1 higher, since a paper's Dmax on a given printer is rarely known better than that; and the level at which the sky reaches L\* 15;
- what the program took as the dust and as the sky on this image;
- in red, when the file has no sky coordinates: "The file has no sky coordinates (WCS), so the dust clouds could not be looked up in the catalogue; the dust was found by darkness alone." This is not an error (see [The sky coordinates (WCS)](#the-sky-coordinates-wcs)).

Each row has a **Preview** button, and under the table there is a **Dust / sky map** button: both open a window of their own, described below.

**LEVEL AND L\*: THE LANDMARKS OF THE TAB** gives the tab's landmarks on both scales: the paper black of each medium, L\* 15, the recommended background, the highlights. The level is that of a grey with the same L\*: the figure to look for on Siril's histogram when you pull the curve. **HOW TO READ THE TAB**, at the bottom, explains the tab in eight short paragraphs.

> **Two things the simulation cannot know.** It lifts the image with a simple curve. A real stretch from the linear data to the same background usually keeps the shadows lower than this curve does, so take the recommended level as the least the stretch will need, and check the new image again. And it takes the paper's black as a hard limit, under which everything prints as one black. A lab that converts with black point compensation squeezes the darkest tones onto the paper's black instead, so "pure black" is then the worst case.

<details>
<summary><b>Technical detail:</b> the curve of the simulation</summary>

Each target is reached with a gamma curve, the same on every channel, chosen so that the background level lands exactly on the target:

```
new value = old value ^ gamma        gamma = ln(target) ÷ ln(background)
```

For a background of 0.127 and a target of 0.16, gamma is about 0.89, the 0.887 of the 0.16 row in the screenshot (the table uses the background's unrounded value). The dust and the sky are then measured again on the curved copy, on the same patches. The exact level under the table is searched the same way, in steps of 0.01 up to 0.60.

</details>

<details>
<summary><b>Technical detail:</b> how the dust and the sky are found</summary>

The image is cut into patches of 32 x 32 pixels, and each patch is read as the L\* of its average brightness, so that noise and single pixels do not count. The patches are then sorted into five kinds by comparing them with each other, on one of two paths. The report says which path was taken, and why.

- **The band path**, for a wide Milky Way frame with sky coordinates. The band is the zone less than 10 degrees from the plane of the Milky Way; the sky is modelled from the patches outside it. A patch is **dust** when it is darker than the band around it (about 480 pixels around) or than the modelled sky, by 4 times the sky's noise; a **bright cloud** when it is 8 times the sky's noise above the band around it; a **peak** when it is among the brightest 0.1 % of the patches. The rest of the band is **band**, and so is a patch outside it that stands 8 times the sky's noise above the modelled sky; the rest outside the band is **sky**. This path needs the band and the sky outside it to hold at least 10 % of the patches each, and a frame at least 20 degrees across in galactic latitude, the band's width: it is made for wide frames, where the band is a strip with sky beside it.
- **The sky path**, for every other image: no coordinates, a deep-sky frame, or a frame too narrow to show the band as a strip. The sky is modelled as the middle level of each zone of the image; a **nebula** patch is more than 3 times the sky's noise above it, a **dust** patch as much under it, the **bright nebula** is the brightest part of the nebula, and the **peaks** are as above.

On either path, a patch lighter than the average sky, the middle sky patch, is not counted as dust, however bright its surroundings: the faint edge of a nebula, or a lane of the band that is still lighter than the sky outside it, stays nebula, band or sky.

On either path, the **sky's L\*** is that of the middle sky patch, and the **dust's L\*** is the darker of two figures: the level under which a quarter of the dust patches lie, when the dust holds at least 5 % of the patches (fewer are only small cores or artefacts), and the darkest 1 % of the sky patches. So when the dust sits exactly on the paper's black, three quarters of the dust patches keep tones above it. The intervals of the **Show intervals** list are read on the same patches: from the level under which a quarter of them lie to the level under which three quarters lie, or from a tenth to nine tenths.

The sky's noise is measured on the patches themselves, so these limits follow the stretch: on a brighter stretch they are more L\* apart.

</details>

#### The Preview window

The **Preview** button of a row shows the whole image with its background moved to that row's level, in a window of its own. The line at the top gives the row's figures: the strength of the curve, the L\* of the dust and of the sky, and the paper's black.

[[img/AstroPhotoAnalyzer/Preview.PNG]]

Its two check boxes colour the patches the table counts:

- **under paper black**, in red: what would print as flat black;
- **between paper black and L\* 15**, in amber: what the paper prints, but the eye barely tells apart.

Each box's label gives its share of the patches. Both start unticked, so the window opens on the image alone. On screen the lifted image looks washed out; on paper, the paper's black brings it back. Esc closes the window; F1 opens this section of the manual.

In the screenshot the background is moved down to 0.10, and the dark clouds of the band turn red: at that level they would print as one black.

#### The Dust / sky map window

**Dust / sky map**, under the simulation table, shows the whole image with its patches coloured by their kind: the dust, the sky and the three brighter kinds, each in its own colour.

[[img/AstroPhotoAnalyzer/DustSkyMap.PNG]]

The legend on the left, under **LAYERS**, gives each kind's share of the patches and what it means on this image; the dust's line also says that a patch lighter than the average sky is not counted as dust. Each kind has its check box, so that you can look at one at a time. The map is there to check by eye, on your own images, that the program took for dust and for sky what you would.

With sky coordinates, the map also circles the catalogued dark clouds and writes the names of the darkest 15 on the image. The list **CATALOGUED DUST CLOUDS** names them all, each with its L\*, its target (the background level at which that cloud reaches exactly the paper's black) and its number of patches; **All** and **None** tick or untick them together. Without coordinates the clouds' box is greyed out. Esc closes the window; F1 opens this section of the manual.

In the screenshot, of a darker stretch of the same field, with sky coordinates, only the dust is ticked: the dark lanes along the Milky Way, 11.8 % of the patches, painted in amber. The list under the legend starts with the darkest clouds: the first sits at L\* 0.5, and only a background of 0.257 would bring it up to the paper's black.

### Export

This tab holds the figures behind the first section of the report: which file to send to the lab.

[[img/AstroPhotoAnalyzer/Export.PNG]]

**JPEG: HOW MUCH THE IMAGE CHANGES AT EACH QUALITY.** The program saves the image as a JPEG at the qualities 100, 95 and 90, with the colour kept at full resolution (the 4:4:4 setting), opens it again and compares it with the original. For each quality:

- **size**: how large the JPEG comes out;
- **mean err**, **max err**, **p99**, **p99.9**: how far the values move from the original, in levels of 0..255: on average, at most, and the most that 99 % and 99.9 % of the values move;
- **> 2 lev** and **mean level**: how many of the values move by more than 2 levels, and at what level they lie on average. A low level means the dark sky, where JPEG does worst and where its squares show on a smooth background.

A quality whose largest change passes 10 levels is not recommended, and at quality 100 more than 5 % of the values moving by over 2 levels is a caution. In the screenshot, quality 95 already reaches 24.7 levels: if the lab takes only JPEG, send quality 100. The paragraphs under the table explain each column. The JPEGs are the program's own, not Siril's or Photoshop's: take the figures as a guide.

**GOING TO 8 BITS** answers whether an 8-bit file is enough:

- **8-bit TIFF, LZW**: the size of the recommended file, the same image at 8 bits with a compression that loses nothing.
- **Rounding from 16 to 8 bits: mean / max / p99.9**: how far each value moves when it is rounded to 8 bits: never more than half a level, which no eye sees. Shown only for a file of more than 8 bits.
- **Shadows lifted, levels 8..120: starting from 16 bits** and **... starting from 8 bits**: what happens if someone lifts the shadows later, as the automatic correction of many labs does. Lifted from the 16-bit file, the shadows fill all their levels; lifted from the 8-bit file, some levels stay empty, and on smooth shadows each empty level can show as a step. When over 20 more levels are missing than from 16 bits, the row says **keep the 16-bit original**: the lab can print the 8-bit file, but keep the 16-bit one for any later edit or another print.
- **Flat areas on the sky taken to 8 bits**: at 8 bits, neighbouring pixels of exactly the same value form flat areas, which on paper can show as steps (banding). The program looks for them in small areas of smooth sky, picked in 5000 places across the frame, and works out how wide they would be on paper. When areas wider than 1 mm cover over 0.10 % of the frame, there is a risk of banding: send the file at 16 bits if the lab takes it, or add a little noise at the export (dither). `n/a` when no smooth sky was found, as in the screenshot.

### Resolution

This tab holds the figures behind the size section of the report: how sharp the image really is, and how large you can print it.

[[img/AstroPhotoAnalyzer/Rezolution.PNG]]

The finest detail an astrophoto holds is the width of its stars, not its number of pixels. **REAL RESOLUTION: THE WIDTH OF THE STARS** measures them:

- **Stars measured**: how many clear, not burnt-out stars the program found. A star must stand above the sky around it by at least 12 times the sky's noise, so that the grain is not taken for stars. Under 20 stars, or under 10 per megapixel, the image counts as starless and the rows below show `n/a` (see [A starless image](#a-starless-image)).
- **Star width (FWHM)**: how wide a star comes out, in pixels, measured at half its brightness; in brackets, the widths a quarter of the stars stay under and a quarter go over. When the two are far apart, the stars are not the same over the frame.
- **Real detail across the width**: how many stars fit side by side across the image: its width in pixels divided by the star width. That is how much detail the file really holds; the extra pixels bring nothing new. In the screenshot, about 1640 for an image 5837 pixels wide. The size table starts from here.
- **Star width (FWHM) in the centre**, then in each of the four corners, with how many stars each zone has (at least 5, otherwise `n/a`); **Corner / centre**: the weakest corner's width divided by the centre's. Over 1.4 the corners are soft (coma, field curvature or a tilted sensor), and the report advises a crop that leaves them out rather than enlarging the whole frame.

**PRINT SIZES** has one row for each width of **Widths to try**:

- **width cm** and **height**: the size of the image on paper, after the crop when you asked for other proportions;
- **dpi**: how many pixels go into an inch of paper at that size;
- **star mm**: how wide a star comes out on paper;
- **point from**: from how far away the eye sees that star as a point, not as a small disc;
- **dist. used**: the viewing distance the size is judged from: the one you gave, or 1.5 x the print's diagonal;
- **outer frame cm**: the size of the framed picture, with the passepartout and the frame.

A size passes when its stars look like points from the distance used. With a **viewing distance** given, the sizes separate, and the recommended one, marked `*`, is the largest that passes (up to 100 cm: over that, the limit is no longer the file but the glass, the weight and the transport). When none passes, the report says so, and suggests smaller widths, or a longer distance if the viewer really stands farther away. Without a distance, each size is judged from its usual distance, which grows with the print as fast as the stars do: every size then looks equally sharp, no size is recommended, and the line under the table says so. Choose the size by the wall, or give the distance.

In the screenshot no distance was given. At every size a star looks like a point only from 1.17 times the usual distance, a little over the 15 % allowed, so the report says the stars look like small discs at every size.

**WHAT A DPI MEANS** is a scale: for each dpi, how large a pixel is on paper and from how far away the eye no longer sees it. Read the **dpi** column of the size table against it, not against 300: 300 dpi is for a photo you hold in your hand. More pixels do not add detail: a star spreads over several pixels anyway.

#### A starless image

A starless image, or one with too few stars, has nothing to measure its detail by. The program then only checks that the pixels do not show on paper: at 180 dpi without a viewing distance, the usual convention, which hides the pixels from about half a metre, when you step closer; with a distance, fewer are enough (58 dpi from 1.5 m). No size is recommended: this says how large the file can be printed without the pixels showing, not how much detail it holds, and a soft nebula may look fine much larger.

<details>
<summary><b>Technical detail:</b> the figures of the size table</summary>

```
dpi          = width in pixels ÷ (width in cm ÷ 2.54)
star mm      = star width in pixels × 25.4 ÷ dpi
point from   = star mm ÷ 0.29          in metres: from 1 m, the eye tells apart about 0.29 mm
usual dist.  = 1.5 × the print's diagonal
```

A size passes when "point from" is not farther than the distance used; when the distance is the usual one, up to 15 % farther is still accepted. In the screenshot, at 50 cm: 5837 ÷ (50 ÷ 2.54) = 297 dpi; a star of 3.56 px is 0.30 mm on paper, a point from 1.05 m; the usual distance is 0.90 m, and 1.05 ÷ 0.90 = 1.17, over the 1.15 allowed. Every width gives the same 1.17, which is why, without a given distance, the sizes do not separate.

Without stars, the dpi needed is 25.4 ÷ (0.29 × distance): 58 dpi at 1.5 m. Without a distance, 180 dpi: pixels of 0.14 mm, which no longer show from 0.49 m.

</details>

### Colour

This tab holds the figures behind the colour section of the report: is the sky neutral, and are the corners and the edges even with it?

[[img/AstroPhotoAnalyzer/Colour.PNG]]

**BACKGROUND COLOUR**:

- **Background colour, R / G / B (0..255)**: the colour of the clean sky, measured only on the sky patches (no Milky Way, dust or nebulae) and without the bottom quarter of the frame, where the horizon and its glow lie. It is not the background level of the Tones tab: that one says how high the sky sits, this one what colour it has.
- **How far from a grey (chroma; a\*, b\*)**: how far the sky's colour is from a grey of the same lightness, on the scale the eye works in. About 2 is the smallest difference you can see beside a grey; on paper, with only the paper's white to compare with, a tint starts to show at 3 to 5. **Over 3, neutralise the sky before printing** (SCNR or Background Neutralization in Siril). a\* says towards green (negative) or magenta (positive), b\* towards blue (negative) or yellow (positive). Lifting the background for the print barely changes the tint.
- **Green against red and blue (G - (R+B)/2)** and **Red against blue (R - B)**: in levels, which way the tint leans: green or magenta, warm or cool; the larger of the two names it. A green sky comes from the glow of the atmosphere (airglow) or from the calibration, a warm one from the horizon or the lights of towns.

In the screenshot the sky is neutral: 2.1 from a grey, under 3.

**CORNERS AND EDGES, AGAINST THE REST OF THE SKY** compares eight zones of the frame with that sky colour: the four corners, each 15 % of the height by 20 % of the width, and the four edges between them. Each row gives the zone's colour and then, after **against the sky**, its difference from the sky on R, G and B, in levels. Each zone is measured on its own sky pixels, so that the Milky Way or a dust lane entering a corner is not taken for a difference in the background; a zone with less than a quarter of sky is measured on all its pixels, and its row says so.

A zone more than 3 levels from the sky is marked `!` and then:

- **neutral**, when its three channels move together: most likely the object itself, such as the Milky Way entering the corner. Look at the edges before you correct anything.
- **coloured**, when its channels move apart: a difference in the background with a colour of its own, such as the glow of the horizon or light pollution. Correct it on the linear data, before the stretch (GraXpert, for example), or keep it as part of the picture; do not correct it with a local curve on the stretched image. A zone darker than the sky on every channel may also be dust at the edge of the frame, or an uneven background left over: look at it yourself.

In the screenshot the upper-left corner is darker than the sky, with a colour of its own, and the lower-right corner and the bottom edge are warmer, as the glow of the horizon or light pollution makes them. In a black-and-white image there is no colour, and a `!` only means "different from the sky".

<details>
<summary><b>Technical detail:</b> the cast and the coloured zones</summary>

The sky's colour is the middle value of each channel over the sky patches. It is turned into CIE L\*a\*b\*, and its distance from a grey of the same L\* is the chroma:

```
chroma = √(a*² + b*²)        over 3: a cast
```

In the screenshot the chroma is 2.1, with a\* −1.8 (a little towards green) and b\* +1.1 (a little towards yellow).

A zone is flagged when, on some channel, it differs from the sky by more than 3 levels. It is coloured when its channels also differ from each other by more than 3 levels and by more than half of their average difference; otherwise it is neutral. An edge flagged with the colour of the corner beside it, and less than that corner, is taken as the corner's glow reaching along it, and the report gives it one line, the corner's.

</details>

### Curves Editing

Suggested contrast curves, made for this image. The tab is filled right after the analysis, so it is ready when you open it.

[[img/AstroPhotoAnalyzer/Curves-Editing.PNG]]

The gallery shows **The original**, then three or four suggestions: **Gentle**, **Moderate**, **Strong** and, when the brightest parts still have room, **Maximum**. Browse them with **< Back** and **Next >**, or with the Left and Right arrow keys; the suggestion's name and its place, such as "Strong 4 / 5", sit between the two buttons. The image fills the tab, and it is computed again by itself when the window grows.

What the curves do: they never move the sky. They spread the tones above the sky (the faint band or nebula, the bright clouds, the brightest parts), taking the brightest parts towards 0.92 of the scale. Gentle goes half the way to the full curve, Moderate three quarters of it, Strong all of it, and Maximum lifts the brightest parts up to 0.92. Under the sky, a curve for print can also put the dust on the paper's black: see [Put dust on paper black](#put-dust-on-paper-black) below. A sky too dark for paper is not a curve's job: lift it when you redo the stretch, as the [Tones](#tones) tab says, then come back.

**Contrast curves for:** **Print** or **Screen**. **Print** adds the paper's checks to what is written under the image, and can move the dust, with the **Put dust on paper black** box beside the two choices. **Screen** gives the curves without the dust moved and without the paper's checks.

Under the image, each suggestion shows its evidence:

- **the curve's points**: where each kind of patch goes, as "the input value > the output value", for example "band 0.323 > 0.378";
- **L\* before** and **L\* after**: the lightness of the five kinds of patches, before and after the curve;
- with the dust moved, four lines about the dust: see [Put dust on paper black](#put-dust-on-paper-black);
- **the noise in the sky grows by ... %** (or **drops by ... %**): a steeper curve brings out the noise too;
- **burnt-out pixels**: the share of pixels with a channel at 0.995 or over, before and after;
- with **Print**, in red, the paper's checks that fail: a background too dark for paper, or noise in the sky that the curve takes above what suits a print ("denoise before, or choose a gentler variant");
- with **Print** and an ICC profile, the share of the colours the paper cannot reproduce, before and after the curve, the same figure as on the [Soft proof](#soft-proof) tab. It is a figure only: what the paper cannot hold is fitted on the [Colours for paper](#colours-for-paper) tab or in your editor, not with the curve.

Two buttons under the image, for a suggestion:

- **Curve...** opens the curve's points and its charts in a window of their own, to redo the curve by hand in Siril: see [The Curve window](#the-curve-window) below.
- **Save as...** writes a new FITS file with the curve applied to the whole image (see [The files AstroPhotoAnalyzer writes](#the-files-astrophotoanalyzer-writes)). The image you opened is never changed, and saving over it is refused.

When no curve can be suggested, the tab says why in red: the brightest parts are already at 0.92 of the scale or over, so there is no room for contrast without darkening something; or one of the five kinds of patches is empty on this image.

In the screenshot the suggestion is **Gentle**, the second of five, with the box ticked. Above the sky, the band goes from L\* 35.1 to 40.9 and the brightest parts from 70.3 to 78.2. The sky stays at L\* 17.4, and the dust goes from L\* 6.8 down to 3.4, the black of this paper at Dmax 2.43. On paper, the difference between the dust and the sky grows by 32 %; the price is 70 % more noise in the dust, and 2.4 % of the image printing as solid black instead of 0.7 %. The noise in the sky grows by 1 %. No line is red: on this version of the picture the sky sits at L\* 17.4, above the L\* 15 the eye needs on paper.

#### Put dust on paper black

A paper cannot print anything darker than its own black. When the dust of the image sits above that black, the print leaves the paper's darkest tones unused, and the dust stands out from the sky less than it could. With the **Put dust on paper black** box ticked, each suggestion for **Print** also lowers the dust until it sits right on the paper's black, so that the dust and the sky are as far apart as the paper allows. A dust that sits under the paper's black is lifted onto it instead, so that less of it prints as one solid black.

- **The sky stays where it is.** The curve holds the dark part of the sky in place (the point called "dark sky"), so only the tones under it move.
- **The move is the same for every suggestion.** Gentle, Moderate, Strong and Maximum differ only above the sky; under it, each takes the dust as far as it can go.
- **The paper's black comes from the Dmax** in the parameters. Choose the paper's ICC profile, or write its Dmax, before you judge the result.
- The box is ticked when the program starts, and your choice is kept when you open another image. The suggestions with the dust moved and those without are both kept once computed, so ticking and unticking the box shows each at once.

With the dust moved, the evidence under the image has four more lines:

- **the dust on the paper's black: from L\* ... to ...**, with the paper's black and the Dmax it comes from. When the line ends with "further than that the curve would no longer rise smoothly", the dust went only part of the way;
- **on paper, the difference between the dust and the sky grows by ... %**: what the move is for;
- **the noise in the dust grows by ... %**: the price. The dark tones are pulled apart, and the grain in the dust is pulled apart with them. Look at the dust in the image before you save;
- **solid black on paper**: the share of the image that falls under the paper's black and prints as one black, before and after.

The sentence under the evidence changes too: it says that the dust is put on the paper's black and that the dark part of the sky is held in place. A FITS saved from such a suggestion says the same in its `HISTORY` lines.

When the box can do nothing, it is shown unticked and greyed out, with the reason beside it:

- **only for print: a screen has no paper black**: **Screen** is chosen;
- **not on this image: no dust was found in it ...**, **... it has too little dust ...** or **... the darkest part of the sky is darker than the dust ...**: the image has no dust of its own to move. On the [Tones](#tones) tab, the dust's figure of such an image comes from the darkest part of the sky. Dust counts when it covers at least 5 % of the image;
- **not on this image: the sky itself is too close to the paper's black ...**: there is no room between the sky and the paper's black to put the dust in. Lift the background when you redo the stretch, as the Tones tab says;
- **the dust is already on the paper's black**: there is nothing to move.

#### The Curve window

**Curve...** shows the suggestion as numbers and as two charts, so that you can make the same curve yourself in Siril.

[[img/AstroPhotoAnalyzer/Curves-Editing_Result.PNG]]

- **CURVE POINTS**, on the left: one row for each point of the curve, with its **input** and its **output** to three decimals, on Siril's 0 to 1 scale, the same on R, G and B. The first and the last row are the two ends of the curve. Each row between them is one kind of patch, with its L\* before and after the curve. With the dust moved there is one more row, **dark sky**: the dark part of the sky, which the curve holds in place. On some images a row **under the dust** is added as well, a point that only keeps the curve smooth towards black. Neither has an L\*: they are points of the curve, not kinds of patches.
- **WHOLE CURVE**: the curve over the whole scale, the input across and the output up. The diagonal line means "no change": where the curve runs above it, the tones come out lighter, and where it runs under it, darker. Each point's name is written at the top of the chart, above the point; where two names would run over each other, the second starts lower.
- **THE SHADOWS ENLARGED**: the bottom of the same curve, where the dust and the sky lie, too small to read on the first chart.

To redo the curve in Siril, use *Curves Transformation* in the *cubic spline* mode, with the same points: the sentence at the top of the window says so. Esc closes the window; F1 opens this section of the manual.

In the screenshot, Gentle takes the dust from 0.082 down to 0.039, holds the dark sky (0.145) and the sky (0.167) where they are, and lifts the band from 0.323 to 0.378, the bright clouds from 0.509 to 0.609 and the brightest parts from 0.674 to 0.768. On the second chart the curve runs under the diagonal up to the dark sky, where the dust is darkened, and above it from the sky on.

### Colours for paper

Some of the colours a screen shows, a paper cannot print: usually deep, saturated colours, above all in the shadows. On paper they come out another colour or another tone, and a smooth run of colour can end in a flat patch. This tab brings those colours within the paper's reach, and can save the result as a new file.

It needs the paper's ICC profile (**From ICC profile...**, beside the Dmax); without one it shows only a sentence saying so. It is computed by itself after the analysis, once the soft proof is ready, and the tab says `fitting the colours to the paper...` meanwhile. The fit is made on the whole image, once for each of its three variants, so it takes a while: about a quarter of a minute for a 23-megapixel image, during which the program needs about 3 GB of memory.

[[img/AstroPhotoAnalyzer/ColoursForPaper.PNG]]

The image is a comparison across a vertical line. Left of the line is the image as it is, marked **Before**; right of it the same image with the colours fitted, marked **After**. Drag the line, or the handle in its middle, to move it across the image: at the left edge only the fitted image is left, at the right edge only the image as it is. Both sides show the image's own pixels, not a simulation of the paper; for that, see the [Soft proof](#soft-proof) tab.

There are three variants of the fit. Each takes the colours the paper cannot reproduce and lowers their saturation, each along its own hue and at its own tone, just enough for the paper to print it. The lightness and the hue of every pixel stay what they were.

The fit stops a little inside the paper's limit, so the colours the paper only just holds are eased too. No two programs draw that limit in the same place: a file fitted exactly onto this program's limit could still show a few marks in the gamut warning of another, Lightroom's for one. With the small reserve, almost nothing is left for the other program to mark.

- **Exact** changes only the colours the paper cannot print, or prints only just, each by just enough to sit a little inside the paper's limit.
- **Soft** and **Softer** also ease the colours near the paper's limit, from 90 % and from 80 % of it, so that a run of growing saturation keeps its steps instead of ending flat.

**< Back**, **Next >** and the arrow keys move between the three; the variant's name and its place, such as "Soft 2 / 3", sit between the two buttons. Only the After side changes: Before is always the image you opened.

**show what does not fit**, ticked by default, paints in red the pixels whose colour the paper cannot print: on the Before side those of the image as it is, the same warning as on the [Soft proof](#soft-proof) tab; on the After side those still left after the fit. Untick it to see the two sides clean.

On the image, the mouse wheel zooms around the cursor, up to 8:1; drag with the left button to move it; a double click fits it again. The two sides zoom and move together, and the line stays where you put it. The tab shows the whole image, so at a high zoom you see its real pixels, one by one. Only an image of more than 64 megapixels is shown as a reduced copy, and the sentence under the image then says so.

Do not expect the two sides to look different. In the tests they looked the same to the eye: the fit changed a few pixels in a hundred, most of them by less than the eye can tell, mostly in the darkest tones. That is the point of it: the paper's warning goes away at no visible cost. To see where the fit worked, leave the red on and look at the marks on the Before side.

Under the image, for the variant shown:

- the share of the colours the paper cannot reproduce, before and after;
- how many pixels changed, and how much saturation they lose, on a scale where 3 is just visible;
- when more pixels changed than the warning marks, a line saying why: the fit stops a little inside the paper's limit, at 3.5 where the warning starts at 4, on that same scale;
- how many of the colours the paper cannot reproduce are dark tones (under L\* 15);
- in red, the share of the pixels whose tone is too dark for the paper, however little saturation they keep: they stay as they are, and only a higher background, when you redo the stretch, brings them in (the [Tones](#tones) tab);
- **by hand, in another program**: a mask on the tones under a given L\*, with the saturation lowered to a given percentage, and the share that would leave of the colours past the limit the fit stops at.

In the screenshot the variant is **Exact**, the image is zoomed in on the core of the Milky Way, and the line stands in the middle. The red marks left of the line are dark, saturated clouds the paper cannot print: 0.3 % of the pixels, nine in ten of them dark tones. Right of the line none is left. The fit changed 0.4 % of the pixels, a little more than the warning marks, and the line under that figure says why. Half of the changed pixels lose at most 1.2 on the scale where 3 is just visible, and 99 in 100 at most 17.4. By hand, the last line says, the same would take a mask on the tones under L\* 14 with the saturation at 55 %, and would still leave 8.5 % of the colours past the limit the fit stops at.

**Save as...** writes the chosen variant, applied to the whole image, as a new **FITS** or a **16-bit TIFF**, chosen in the save dialog, where the kind of the image you opened is proposed. The TIFF is uncompressed, about 135 MB for a 23-megapixel image, and carries the image's ICC profile, or the standard sRGB profile when the image had none. The save takes 10 to 30 seconds for a 23-megapixel image: every colour that lands on the paper's limit is checked again through the profile. The image you opened is never changed, and saving over it is refused.

### Soft proof

What the paper would do to the image, seen on screen through the paper's ICC profile, the way Lightroom Classic's soft proofing shows it. For looking only: nothing is changed and nothing is written. It needs the paper's ICC profile (**From ICC profile...**); without one it shows only a sentence saying so.

[[img/AstroPhotoAnalyzer/Soft-proof.PNG]]

The controls at the top:

- **Rendering (intent):** how the colours the paper cannot print are brought within its reach, as the lab's software would do it.
  - **Perceptual**: every colour moves a little, so that the ones the paper cannot print fit too. The usual choice for a photograph.
  - **Relative**: the colours the paper can print stay as they are; the others move to the nearest one it can. The image's black becomes the paper's black (black point compensation), as in Lightroom.
  - **Relative, no black point compensation**: like Relative, but everything darker than the paper's black prints as that same black, and its detail is lost. This is how the [Tones](#tones) tab counts what is lost in the black; Lightroom does not have it.
- **Colours the paper cannot reproduce** paints in red the pixels whose colour or tone the paper would change by more than 4, on a scale where about 2 is the least difference an eye sees side by side. The same rule gives the figure of the Curves Editing tab.
- **Original** shows the image as it is, without the simulation, inside the same margin, to compare.
- **Margin:** the colour around the image. **Paper white** by default: the paper's own white, the colour the image's white becomes on paper, so that the eye has it to adapt to. The others are fixed greys, from **White** to **Black**.
- **Compare with another image...** puts a second image through the same paper profile and shows the two side by side, across a line; see [Comparing with another image](#comparing-with-another-image) below.
- **Full screen** shows the same proof over the whole screen, with nothing else on it. The controls, with a **Close** button, appear when the mouse goes to the top of the screen. Keys: **G** shows the colours the paper cannot reproduce, **O** the original, **I** moves to the next rendering; **Esc** or **Close** leaves the full screen; **F1** opens this section of the manual.

On the image, the mouse wheel zooms around the cursor, up to 8:1; drag with the left button to move it; a double click fits it again. The proof is made on the whole image, so at a high zoom you see its real pixels, one by one; only an image of more than 64 megapixels is shown as a reduced copy, and the sentence under the image then says so. The paper's white shows as its own colour and its black as its own grey: the print as it would look beside a white sheet.

The proof appears a few seconds after the analysis. A rendering chosen for the first time takes a second or two on a 23-megapixel image; after that, going back to it is quicker.

Under the image: the profile and the rendering; the share of the colours the paper cannot reproduce; the paper's white in L\*a\*b\* (the colour the image's white becomes on paper) and its black in L\* and Dmax, the same black as on the Tones tab. In the screenshot the paper's white is L\* 96.9, slightly warm, and its black L\* 3.4.

The controls stay as you left them when you open another image, and start afresh when you start the program.

#### Comparing with another image

When you have two versions of a picture, two stretches for instance, and want to know which one the paper treats better, you can look at both proofs at once.

Press **Compare with another image...** and choose the second file: a TIFF, PNG, FITS or JPEG, like the image you opened. It is put through the same paper profile, with the same settings, and the image becomes a comparison across a vertical line:

[[img/AstroPhotoAnalyzer/Soft-proof_compare.PNG]]

- **Left of the line** is the image you analysed; **right of it** the one you chose. Each side carries its file's name at the top.
- Drag the line, or the handle in its middle, to move it across the image: at the left edge only the second image is left, at the right edge only the first.
- Every control acts on both sides: the rendering, **Original** and the margin. **Colours the paper cannot reproduce** marks each side by its own pixels.
- The mouse wheel, the drag and the double click work as before. The two sides zoom and move together, and the line stays where you put it.
- Under the image, a sentence says which file is on which side, and the share of the colours the paper cannot reproduce is given twice, once for each file, with its name in front.

While you compare, the button is replaced by two others:

- **Change the image...** chooses another file for the right side. The line stays where it was.
- **Stop comparing** goes back to the single image.

Things to know:

- **The two images must be the same size**, pixel for pixel, as two versions of one picture are. A file of another size is not taken: a sentence in red says why, and what was on screen stays as it was. The same happens with a file that cannot be read, or with an image that is not stretched yet.
- **The second image is only proofed, not analysed.** The report and the other tabs stay those of the image you opened. To see the second one's report, open it with **Open image...**.
- **The comparison belongs to the image you opened.** It stays when that image is analysed again, after you change a parameter or the paper's profile for instance, and the second image is then proofed again with the new settings. It ends when you open another image, and it is not remembered when you close the program.
- **In full screen** the same buttons sit among the controls at the top, and the comparison works the same way; no key starts or stops it. The line and the zoom there are separate from those in the tab. When a file is not taken, the controls show by themselves, so that you see the reason.

In the screenshot two versions of the same picture are compared, in the Relative rendering, with the line in the middle. Of the image analysed, on the left, the paper cannot reproduce 0.3 % of the pixels; of the other, on the right, 2.1 %: on this paper the second would lose more of its colours.

### Crop with aspect ratio

This tab is for a print that goes into a frame you already have. A frame has its own proportions, and an image rarely has the same ones: something must be left out. Here you say how large the frame is, choose on the image which part stays, and save that part as a new file of the same kind as the image, with no loss.

It needs no ICC profile and no computing: it is ready as soon as the image is analysed.

[[img/AstroPhotoAnalyzer/Crop.PNG]]

**The frame.** Type the frame's size in **Frame width (cm)** and **Frame height (cm)**, with a decimal point: `70` and `54.62`. The two numbers are taken as you type them: 70 by 50 gives a rectangle wider than tall, 50 by 70 one taller than wide. Until both fields hold a number, the tab shows the image alone and asks for the two sizes; a field that is not a number above 0 is named in red.

**The rectangle.** As soon as both sizes are there, a rectangle with the frame's proportions appears over the image, as large as fits, in the middle. What is outside it is darkened: that is the part that will not be in the saved file.

- **Drag inside the rectangle** to move it.
- **Drag one of its four corners** to make it smaller or larger. The opposite corner stays where it is.
- Its proportions always stay the frame's. It cannot leave the image, and it cannot get smaller than 64 pixels on its short side.
- **Largest** puts it back as large as fits, in the middle. Changing either size does the same.

The image fills the tab and cannot be zoomed. It is a reduced copy: on a 23-megapixel image on a Full HD screen, one pixel of the screen is about four pixels of the image, so that is how finely the rectangle can be placed. The saved file is cut from the full image.

**Under the image**, for the rectangle as it is now:

- the size that stays, in pixels, its share of the image, and the pixels cut away on each side;
- how fine the print would be on that frame, in pixels per inch (ppi): the pixels kept across the width, divided by the frame's width in inches. Cut a smaller part of the image and the same frame gets fewer pixels per inch;
- the kind of file **Save as...** will write.

**Save as...** writes the part inside the rectangle as a new file. The name proposed is the image's name followed by `_cropped_` and the two sizes, such as `result_cropped_70x54.62.fit`, beside the image unless you choose another place. The file is of the same kind and depth as the image you opened, and its pixels are the image's own, none of them changed:

| The image you opened | The file that is saved |
| --- | --- |
| a FITS: 8, 16 or 32-bit whole numbers, 32 or 64-bit real numbers | a FITS of the same kind, with the same header; its sky coordinates still point at the same sky |
| a TIFF of 8 or 16 bits | a TIFF of the same depth, uncompressed, with the image's ICC profile |
| a PNG | a PNG, 16-bit when the image is 16-bit, with the image's ICC profile |
| a JPEG | an 8-bit TIFF with the JPEG's pixels. A JPEG saved again as a JPEG would be compressed a second time and lose detail, so the tab says it writes a TIFF instead |

A FITS is written at once. A large PNG takes ten to twenty seconds, since it is compressed; the tab says "writing the file..." meanwhile, and if you close the window in that time it closes by itself once the file is whole. The image you opened is never changed, and saving over it is refused.

Things to know:

- **The crop is not analysed.** The report and the other tabs still describe the whole image. To see the sizes, the proof and the rest for the part you kept, open the saved file with **Open image...**.
- **It is not the Print proportions field.** That field, among the parameters, only tells the table of print sizes to count on an image cut to those proportions, in the middle; nothing is written. This tab cuts for real, where you choose.
- **The two sizes stay** when you open another image: the frame is the same. The rectangle starts again as the largest one on the new image. It stays where you put it when the same image is analysed again, after you change a parameter or the paper's profile.
- **A plate-solved FITS stays plate-solved.** The cropped FITS can be given in the **Sky coordinates (WCS) from a FITS** field for an image cut the same way.
- **A TIFF or a PNG keeps its pixels and its ICC profile, nothing else**: a transparency channel, a second page and the file's other notes are not carried over, and a compressed TIFF comes out uncompressed. A TIFF of 32 bits per sample is not cropped; the tab says so in red: save it from Siril at 16 bits first.

In the screenshot the frame is 70 by 50 cm, and the rectangle was dragged to the left, so that more is cut from the right: 5414 x 3867 pixels stay, 92.8 % of the image, with 94 pixels cut on the left and 329 on the right. On a frame 70 cm wide that is 196 pixels per inch. The image is a 16-bit TIFF, so a 16-bit TIFF is what the save writes; the last line shows the file just saved, its name ending in `_cropped_70x50.tif`.

<details><summary><b>Technical detail: how the cut is made</b></summary>

The rectangle is in whole pixels, so its proportions are the frame's to within half a pixel: the height is the width divided by the frame's width-to-height ratio, rounded (or the width from the height, when the rectangle is as tall as the image).

```
70 x 50 cm on 5837 x 3867 px:  width = 3867 x 70 / 50 = 5413.8 -> 5414 px
pixels per inch              =  5414 / (70 / 2.54)    = 196
```

A FITS is cut on the file itself: the bytes of the rows and columns inside the rectangle are copied as they are, so every value keeps its exact number, whatever the kind of FITS. The header is copied too. Only the size of the image (`NAXIS1`, `NAXIS2`) is rewritten and, in a plate-solved file, the reference pixel of the sky coordinates (`CRPIX1`, `CRPIX2`) is moved by what was cut before it, which is why the cropped file still points at the same sky. A few `HISTORY` lines say what was cut and for which frame.

A TIFF or a PNG is written from the pixels the program read, at the file's own 8 or 16 bits, which hold them exactly.

</details>

## From Siril to the lab

A typical order of work, which follows the sections of the report:

1. Finish the image in Siril and export it stretched, at full size, as a 16-bit TIFF with the sRGB profile.
2. Open it in AstroPhotoAnalyzer. Choose the paper's ICC profile with **From ICC profile...**; it is remembered for the next time. Give the viewing distance if you know where the print will hang, and press **Analyse**.
3. Read the **Report** from the top.
4. If the second section asks for another background level, go back to the linear image, stretch it again to about that level, export it and analyse the new file. The **Preview** of that row on the Tones tab shows what it would give.
5. If the third section finds a colour cast or a coloured corner, correct it on the linear data (background neutralisation, gradient removal) and stretch again.
6. Choose the size from the fourth section, and adjust the denoise from the fifth.
7. Optional: look at the suggested curves on the **Curves Editing** tab and at the fitted colours on the **Colours for paper** tab. Redo what you like in your editor, or save it as a new file and go on from that one.
8. Look at the **Soft proof**, in the rendering the lab uses. If you hesitate between two versions of the picture, compare their proofs there with **Compare with another image...**.
9. If the print goes into a frame you already have, cut the image to the frame's proportions on the **Crop with aspect ratio** tab and save it. Open the saved file and read its report: the sizes and the proof are then those of the part that will be printed.
10. Export the file the first section asks for, an 8-bit TIFF with LZW compression or a JPEG at quality 100, and send it to the lab. Keep the 16-bit original.

## The files AstroPhotoAnalyzer writes

AstroPhotoAnalyzer never changes the image you open. It writes a file only when you ask for one:

| What you press | The file | What it holds |
| --- | --- | --- |
| **Save the report...** in the top bar | `Report.txt` beside the image, unless you choose another place | the report as text, the one **Show the text report** unfolds |
| **Save as...** on the Curves Editing tab | the image's name and the suggestion's, such as `result_Moderate.fit`, beside the image unless you choose another place | the whole image with the curve applied, as a FITS |
| **Save as...** on the Colours for paper tab | the image's name and the variant's, such as `result_Soft.tif` or `result_Soft.fit` | the whole image with the colours fitted, as a 16-bit TIFF or a FITS |
| **Save as...** on the Crop with aspect ratio tab | the image's name, `_cropped_` and the frame's two sizes, such as `result_cropped_70x54.62.tif` | the part of the image inside the rectangle, as a file of the same kind and depth as the image (an 8-bit TIFF from a JPEG) |

- The names follow the window's language: in Romanian, `Raport.txt` and the Romanian names of the suggestions and the variants.
- A FITS made from a FITS keeps its header (the sky coordinates, the exposure, the instrument) and its kind of numbers, and adds `HISTORY` lines naming the suggestion and its points, or the variant and the paper. Made from a TIFF, PNG or JPEG, it is a 32-bit FITS, without the image's ICC profile. The coordinates borrowed through the **Sky coordinates (WCS) from a FITS** field serve the analysis only and are not written. The new FITS opens in Siril the same way up as the image you analysed.
- The TIFF of the paper fit is 16-bit and uncompressed, with the image's ICC profile inside it (the sRGB one when the image had none), and the variant named in its description.
- A crop changes no pixel. A cropped FITS has the same kind of numbers and the same header as the image, with its size and its sky coordinates brought in line with the cut, and `HISTORY` lines naming the frame and the part kept. A cropped TIFF or PNG has the image's depth and its ICC profile, and no profile when the image had none.

AstroPhotoAnalyzer also keeps:

- **the ICC profile you chose**, in `%LOCALAPPDATA%\AstroPhotoAnalyzer\settings.json`, so that it is still in use the next time;
- **a log** of what it did, for the day something goes wrong: `log\AstroPhotoAnalyzer.Wpf.log` next to the program, or in `%LOCALAPPDATA%\AstroPhotoAnalyzer\log` when the program's folder cannot be written. It holds at most five files of 1 MB. Since the log is written next to the program, keep the program outside your image folders.

## When something goes wrong

| What you see | What to do |
| --- | --- |
| "The analysis failed", with `the image looks LINEAR (median 0.0040, under 0.02): ...` | The image is not stretched yet. Stretch it in Siril, export it and open the result. |
| "The analysis failed", with `unsupported format: '.cr2'. Accepted: .fit, .fits, .fts, .tif, .tiff, .png, .jpg, .jpeg.` | Open a finished image, exported as a TIFF, PNG or FITS, not a camera's raw file. |
| "The analysis failed", with `--wcs: the FITS is ... px, the image ... px: a WCS is lent only between images of the same size.` | The FITS in the **Sky coordinates (WCS) from a FITS** field is not the size of the image: the image was cropped or resized after the stack. Give the FITS of the same size, or empty the field. |
| "The analysis failed", with `--wcs: the FITS has no WCS ...` | That FITS was not plate-solved. Plate-solve it in Siril and save it, or empty the field. |
| "The analysis failed", with `distance: '1,5' is not a number (use the point as the decimal separator)` | Write the number with a dot: `1.5`. |
| "The analysis failed", with `the passepartout (5.0 cm) is under twice the width of the frame (3.0 cm): ...` | Widen the passepartout, choose a narrower frame, or write 0 for no passepartout. |
| The **ICC PROFILE** line in the top bar is red | The profile chosen last time can no longer be read: its file was moved or deleted. Choose it again with **From ICC profile...**, or press **Clear**. |
| In the **From ICC profile...** window, a profile shows a reason instead of a Dmax, such as `not a printer profile (class 'mntr'); ...` | It is a screen's or a camera's profile, not a paper's. Use the profile of the paper on its printer, from the lab. |
| The Colours for paper and Soft proof tabs show only `the paper's ICC profile is missing: ...` | Choose the paper's profile with **From ICC profile...**. |
| On the Colours for paper tab, **Before** and **After** look the same | Not an error: the fit changes few pixels, and by little. Leave **show what does not fit** ticked: the red on the Before side marks where the fit worked. Zoom in there and drag the line across. |
| On the Colours for paper tab, more pixels changed than the share marked **before** | Not an error: the fit stops a little inside the paper's limit, so it also eases colours the warning does not mark. The line under the figures says so. |
| A file saved from Colours for paper still shows a few marks in another program's gamut warning | Each program draws the paper's limit in its own place, and a profile is least exact in the darkest tones. The reserve leaves almost nothing; the few points that can remain sit at the edge of what the paper holds and change nothing you would see in the print. |
| On the Soft proof tab, after **Compare with another image...**, a sentence in red: `the two images are not the same size (... and ... pixels): only images of the same size can be compared` | The second image was cropped or resized. Choose a version of the same size as the image you opened; export both from the same stack, without cropping one of them. |
| The Tones tab says in red "The file has no sky coordinates (WCS) ..." | Not an error: the dust was found by its darkness alone. For a wide Milky Way frame, give the plate-solved stack in the **Sky coordinates (WCS) from a FITS** field. |
| On the Tones tab, with an interval shown, the dust's figure is outside its brackets | Not an error: on this image the figure comes from the darkest part of the sky, not from the dust patches, and the brackets show the dust patches. The note under the table says why. |
| On the Tones tab, with an interval shown, the end of the rows is cut off | The rows are wider with the intervals. Maximise the window, or choose **None** in the **Show intervals** list. |
| The Curves Editing tab says in red `No curve is suggested: the point "peaks" is already at ...` | The brightest parts are already as bright as a print can take: the image needs no contrast curve. |
| On the Curves Editing tab, the **Put dust on paper black** box is greyed out and unticked | Not an error: on this image, or for **Screen**, the box has nothing to do, and the sentence beside it says why. See [Put dust on paper black](#put-dust-on-paper-black). |
| On the Crop with aspect ratio tab, a sentence in red: `The frame's width is not a number above 0: '70,5'. Write it with a point, for example 54.62.` | Write the size with a dot, `70.5`, and above 0. The same goes for the height. |
| On the Crop with aspect ratio tab, in red: `A TIFF with 32 bits per sample cannot be cropped without loss: ...` | The program reads such a TIFF only converted to 16 bits, so a crop would not hold its own values. Save the image from Siril as a 16-bit TIFF, or as a FITS, and crop that one. |
| On the Crop with aspect ratio tab, the rectangle went back to the middle | You changed one of the two sizes, pressed **Largest** or opened another image. Drag it again. |
| The window does not close while the Crop with aspect ratio tab says `writing the file...` | It is waiting for the file to be whole, and closes by itself right after. |
| **Save as...** says `Not saving over the input image: ...` | Choose another name or another folder. |
| **Save as...** says `... values no longer fit the format of the source FITS (BITPIX 16, ...)` | Nothing was saved. Save the source from Siril as 32 bits, analyse that one and save again. |
| **Save as...** says `The input image is no longer where it was at the analysis (...)` | The image was moved or renamed after the analysis. Open it again. |
| **Save the report...** says in red that the file is being used by another process | Close the file in the other program, an editor or a viewer, and save again. |

**To report a problem**, attach the whole `log` folder (see [The files AstroPhotoAnalyzer writes](#the-files-astrophotoanalyzer-writes)): it holds what is needed to see what happened. It holds the paths of your files and the figures measured on them, not the images.

## Words used in AstroPhotoAnalyzer

- **4:4:4**: a JPEG setting that keeps the colour at full resolution.
- **Background level**: how high the sky sits, on the 0..1 scale: the middle value of the green channel over the whole image. It is not the sky's colour.
- **Band**: the bright strip of the Milky Way across the sky; on the map, the patches of the band that are neither dust nor bright clouds.
- **Banding**: visible steps in a smooth gradient, where neighbouring tones should blend.
- **Black point compensation**: a way of converting an image for a printer that squeezes the darkest tones onto the paper's black, instead of cutting them off.
- **Bright clouds**, **bright nebula**: the brightest parts of the band, or of a nebula.
- **Chroma**: how far a colour is from a grey of the same lightness.
- **Dark sky** (on the Curves Editing tab): the dark part of the sky, the level that only a tenth of the sky's patches lie under. A curve that moves the dust holds it in place.
- **Denoise**: taking the noise out of an image, in Siril or in another program.
- **Dither** (at the export): a little noise added on purpose, so that flat areas break up and show no steps.
- **Dmax**: how black a paper can print; the higher, the deeper its black.
- **dpi**: how many pixels go into one inch (2.54 cm) of paper.
- **Dust**: the dark clouds and dark lanes of the image; on the map, the patches darker than the sky around them and no lighter than the average sky.
- **FWHM**: the width of a star in pixels, measured at half its brightness; the finest detail the image holds.
- **Gamma curve**: a simple curve that lifts or lowers every tone.
- **Gamut**: the colours a paper, a printer or a screen can show.
- **ICC profile**: a file that describes the colours and tones a device can show; here, a printer on a given paper.
- **Interval**: on the Tones tab, the L\* values between which the patches of the dust, or of the sky, lie, without the darkest and the lightest of them.
- **L\***: lightness as the eye sees it, from 0 (black) to 100 (white).
- **Level**: how bright a pixel is, on the 0..1 or on the 0..255 scale.
- **Linear image**: a stack before its stretch, which looks almost black.
- **LZW**: a compression of TIFF files that loses nothing.
- **Nebula**: on an image judged without the Milky Way's band, the patches clearly brighter than the sky.
- **Paper black**: the darkest tone a paper prints.
- **Paper white**: the white of the paper, which the white of the image becomes.
- **Passepartout**: the board between the image and its frame.
- **Patch**: a square of 32 x 32 pixels. The program judges tones on patches, not on single pixels.
- **Peaks**: the brightest 0.1 % of the patches.
- **Pixels per inch (ppi)**: how many pixels of the image fall on one inch (2.54 cm) of the print. More of them means a finer print; a larger print of the same image has fewer.
- **Plate solving**: matching the stars of an image with a catalogue, to know where on the sky each pixel is. Siril writes the result into the FITS.
- **Print-safe**: the dust at or above the paper's black, and the sky at L\* 15 or above.
- **Rendering intent**: the way the colours a paper cannot print are brought within its reach.
- **SCNR**, **Background Neutralization**: tools of Siril that take a green cast, or an even colour cast, out of the background.
- **Sky**: the plain background of the image, without the Milky Way, dust or nebulae.
- **Soft proof**: a preview, on screen, of what the print will look like.
- **sRGB**: the usual colour space of screens and labs.
- **Stretch**: the step that turns a linear stack into an image you can see.
- **WCS**: the sky coordinates of an image, written into the FITS header by plate solving.

## The console version

AstroPhotoAnalyzer also has a console version, `AstroPhotoAnalyzer.exe`. It prints the same report as the text of the Report tab, with the same figures, and can save it to a file. It is not part of the Astro Darkroom zip, but can be built from the source; its options are in the [AstroPhotoAnalyzer README](https://github.com/tcarean/AstroDarkroom/blob/main/AstroPhotoAnalyzer/README.md).
