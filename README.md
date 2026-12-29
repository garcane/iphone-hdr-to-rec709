# iPhone HDR to normal colours (HLG to Rec.709)

iPhone HDR clips often look faded and washed out in an editing program. This repo fixes that. It holds a colour table (a LUT), the exact recipe behind it, and instructions to rebuild everything by hand.

> ### Made for After Effects
> The steps here are written for Adobe After Effects. **They can be adapted to any other platform that handles HDR footage**, such as Premiere Pro or DaVinci Resolve. See [Adapting it to other programs](MANUAL-INSTRUCTIONS.md#e-adapting-it-to-other-programs).

## The problem

iPhones can film in HDR. The brightness is stored in a format called HLG, and the colours in a wide range called BT.2020. If a program reads that as normal video (Rec.709), the colours look faded.

The textbook conversion brings the colours back. But it is bright, so pale walls and floors can turn into flat white. This version is gentler. It is about one stop darker, and it rolls the highlights off softly.

## Quick start in After Effects

1. Check that the clip really is iPhone HDR. See [how to check](MANUAL-INSTRUCTIONS.md#is-the-clip-iphone-hdr).
2. Go to **File > Project Settings > Color**. Set the bit depth to **16 bits per channel** and the working colour space to **None**.
3. Import the clip. Do not override its colour space.
4. Add **Effect > Utility > Apply Color LUT** as the first effect on the clip.
5. Choose `iPhone_HLG_to_Rec709_gentle.cube`.

**Do not use After Effects colour management and the LUT on the same clip.** That converts the colours twice, and the picture looks wrong.

Menu names can differ between versions.

## What is in here

| File | What it is for |
|---|---|
| [iPhone_HLG_to_Rec709_gentle.cube](iPhone_HLG_to_Rec709_gentle.cube) | The LUT. Load this in your editing program. |
| [HOW-IT-WORKS.md](HOW-IT-WORKS.md) | What the conversion does, step by step, with every formula. |
| [MANUAL-INSTRUCTIONS.md](MANUAL-INSTRUCTIONS.md) | How to get the same result if the LUT or anything else does not work. |

## What has been tested

**Tested**

- The LUT matches the written formulas.
- The script in the manual instructions rebuilds the same LUT.
- The ffmpeg conversion has been run on real iPhone HDR clips.

**Not tested**

- The steps have **not** been run inside After Effects, Premiere Pro or DaVinci Resolve. They are based on the maths and on what we could find about each program's settings. Try them on one short clip first, and compare with the [check values](MANUAL-INSTRUCTIONS.md#g-check-values).

## What it does not cover

It is for **HLG** clips only, which is what iPhone HDR video uses. Do not use it for:

- PQ or HDR10 video
- Dolby Vision grading (iPhone clips can carry Dolby Vision data; this conversion ignores it and uses the HLG picture)
- Apple Log
- normal (SDR) video

The look is also a choice. We picked the brightness by eye. You can [make it brighter or darker](MANUAL-INSTRUCTIONS.md#make-it-brighter-or-darker).
