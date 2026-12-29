# Manual instructions

Use this page when the LUT, or anything else, does not work. Each section stands on its own.

- [(a) By hand in After Effects, without the LUT](#a-by-hand-in-after-effects-without-the-lut)
- [(b) Using the LUT in After Effects](#b-using-the-lut-in-after-effects)
- [(c) Rebuilding the LUT from scratch](#c-rebuilding-the-lut-from-scratch)
- [(d) Converting clips with ffmpeg](#d-converting-clips-with-ffmpeg)
- [(e) Adapting it to other programs](#e-adapting-it-to-other-programs)
- [(f) Troubleshooting](#f-troubleshooting)
- [(g) Check values](#g-check-values)

**Please note:** sections (a), (b) and (e) have not been tested inside After Effects, Premiere Pro or DaVinci Resolve. Menu names differ between versions. Try one short clip first.

## (a) By hand in After Effects, without the LUT

Here After Effects does the HDR conversion itself. You then darken the picture and soften the highlights. The result is close to the LUT, but not identical.

1. Go to **File > Project Settings > Color**. Set the bit depth to **32 bits per channel**. Set the working colour space to **Rec.709 Gamma 2.4**.
2. Right-click the clip in the Project panel. Choose **Interpret Footage > Main > Color**. Override the media colour space to **Rec.2100 HLG W203**. ("W203" means 203 nits counts as full white.)
3. Add the **Exposure** effect. Set Exposure to **-0.98**. Leave "Bypass Linear Light Conversion" unticked.
4. Soften the highlights. Add **HDR Highlight Compression** and adjust it by eye. Or add **Curves** and bend only the top end down. This step is an approximation. Curves may not reach detail that is brighter than full white, so try HDR Highlight Compression first.

Do not add the LUT as well.

## (b) Using the LUT in After Effects

> **Warning: do not use colour management AND the LUT together.** Both do the same conversion. Using both converts the clip twice, and it looks wrong.

1. Go to **File > Project Settings > Color**. Set the bit depth to **16 bits per channel**. Set the working colour space to **None**. This turns colour management off.
2. If you changed the clip's colour space in **Interpret Footage** earlier, remove that override.
3. Add **Effect > Utility > Apply Color LUT** to the clip. Make it the **first** effect.
4. Choose `iPhone_HLG_to_Rec709_gentle.cube`.
5. Add any other colour work after it.

If other footage in the project needs colour management, there is a second option. Set the working colour space to Rec.709 Gamma 2.4, and tick **Preserve RGB** for the iPhone clip in Interpret Footage > Color. That should stop After Effects converting this one clip. Then add the LUT.

## (c) Rebuilding the LUT from scratch

You need this if the `.cube` file is lost or damaged, or if you want a brighter or darker version.

1. Install **Python 3** from [python.org](https://www.python.org/downloads/).
2. Open a terminal (Command Prompt on Windows, Terminal on a Mac). Install **numpy**, a maths add-on:

   ```
   python -m pip install numpy
   ```

3. Copy the code below into a plain text file. Save it as `make_lut.py`.
4. In the terminal, go to the folder with that file. Run:

   ```
   python make_lut.py
   ```

On a Mac, you may need to type `python3` instead of `python`.

The script writes `iPhone_HLG_to_Rec709_gentle.cube` in the same folder. It replaces a file with that name if there is one. It also prints the grey check values, which should match [section (g)](#g-check-values).

```python
"""iPhone HDR (HLG, BT.2020) -> normal colours (Rec.709), the "gentle" version.   python make_lut.py [white nits] [knee] [out.cube]
white = how bright the HDR picture may be (in nits) before it counts as full white. 203 is the textbook value and came out washed out
on these gym clips; 400 is the one that looked right. Higher = darker picture. knee = where highlights start to roll off (0-1)."""
import sys, numpy as np
WHITE = float(sys.argv[1]) if len(sys.argv) > 1 else 400.0
KNEE = float(sys.argv[2]) if len(sys.argv) > 2 else 0.5
OUT = sys.argv[3] if len(sys.argv) > 3 else 'iPhone_HLG_to_Rec709_gentle.cube'
PEAK, N = 1000.0, 65

def convert(x):
    # 1. undo the HLG curve: signal -> scene light
    l = np.where(x <= 0.5, x * x / 3, (np.exp((x - 0.55991073) / 0.17883277) + 0.28466892) / 12)
    # 2. scene light -> light on a 1000 nit HDR screen (gamma 1.2 on the brightness only, so colours don't shift)
    y = l @ np.array([0.2627, 0.6780, 0.0593])
    l = l * np.maximum(y, 1e-9)[:, None] ** 0.2 * PEAK
    # 3. exposure: WHITE nits becomes 1.0
    l = l / WHITE
    # 4. wide BT.2020 colours -> Rec.709 colours (this is what brings the reds, teal and skin back)
    l = np.maximum(l @ np.array([[1.660491, -0.587641, -0.072850], [-0.124550, 1.132900, -0.008349], [-0.018151, -0.100579, 1.118730]]).T, 0)
    # 5. roll the highlights off: measured on the strongest channel, all three scaled together, so lights keep their colour
    t = np.maximum(l.max(1), 1e-9); s = np.maximum(t - KNEE, 0) / (1 - KNEE); m = (PEAK / WHITE - KNEE) / (1 - KNEE)
    o = np.where(t > KNEE, KNEE + (1 - KNEE) * s * (1 + s / m ** 2) / (1 + s), t)
    # 6. encode for a normal screen (gamma 2.4)
    return np.clip(l * (o / t)[:, None], 0, 1) ** (1 / 2.4)

if __name__ == '__main__':
    v = np.linspace(0, 1, N); b, g, r = np.meshgrid(v, v, v, indexing='ij')
    c = convert(np.stack([r, g, b], -1).reshape(-1, 3))
    with open(OUT, 'w', encoding='ascii') as f:
        f.write(f'TITLE "iPhone HLG to Rec709 gentle"\nLUT_3D_SIZE {N}\nDOMAIN_MIN 0.0 0.0 0.0\nDOMAIN_MAX 1.0 1.0 1.0\n' + '\n'.join('%.6f %.6f %.6f' % tuple(q) for q in c) + '\n')
    print('wrote', OUT)
    print('grey in -> out: ' + ', '.join(f'{int(q * 100)}% -> {100 * convert(np.array([[q, q, q]]))[0, 0]:.0f}%' for q in (.25, .38, .5, .6, .75, .85, 1)))
```

### Make it brighter or darker

The white value sets the brightness. It is **400** here. A **lower** number gives a **brighter** picture. A **higher** number gives a **darker** one. The textbook value is 203.

Type the white value, then the roll-off point (keep 0.5), then a new file name:

```
python make_lut.py 300 0.5 brighter.cube
python make_lut.py 500 0.5 darker.cube
```

Stay between about 203 and 600. The script is not made for values near 1000 or above.

The check values in this repo are for 400 only. Other white values give other numbers.

## (d) Converting clips with ffmpeg

This makes a new copy of the clip with the colours already fixed. No editing program is involved, so no program setting can go wrong. The original is not changed. ffmpeg is a free command-line tool from [ffmpeg.org](https://ffmpeg.org/download.html). It includes ffprobe.

### Is the clip iPhone HDR?

Run this, with your own file name:

```
ffprobe -v error -select_streams v:0 -show_entries stream=color_transfer -of default=nw=1:nk=1 "clip.mov"
```

| Answer | Meaning |
|---|---|
| `arib-std-b67` | HLG. This is iPhone HDR. Use this conversion. |
| `smpte2084` | PQ or HDR10. Do not use this conversion. |
| `bt709` | Normal video. It needs no conversion. |
| anything else, or nothing | Not marked as HLG. Do not use this conversion. |

If the answer appears more than once, read the first line.

The file ending tells you nothing. Both `.mov` and `.mp4` files can be HDR, and both can be normal video.

### Convert one clip

1. Put the clip and `iPhone_HLG_to_Rec709_gentle.cube` in the same folder.
2. Open a terminal in that folder.
3. Run this as one line. Change `clip.mov` and `clip_rec709.mov` to your own names.

```
ffmpeg -v error -stats -n -i "clip.mov" -map 0:v:0 -map "0:a:0?" -vf "scale=in_color_matrix=bt2020,format=gbrp12le,lut3d=file=iPhone_HLG_to_Rec709_gentle.cube:interp=tetrahedral,scale=out_color_matrix=bt709:out_range=tv,format=yuv422p10le,setparams=range=tv:color_primaries=bt709:color_trc=bt709:colorspace=bt709" -c:v prores_ks -profile:v 2 -c:a pcm_s16le "clip_rec709.mov"
```

The new file is **ProRes 422**. It is marked as normal Rec.709 video. ProRes files are large, so check your free disk space. If the output file already exists, ffmpeg stops and does not replace it.

Import the new file like any normal clip. **Do not add the LUT to it.** It is already converted.

## (e) Adapting it to other programs

### The general rule

Pick **one** of these. Never do both.

1. **Use the LUT.** Turn off the program's own HDR conversion for the clip. Then apply the LUT as the first colour step, in a Rec.709 project.
2. **Let the program convert.** Have it convert HLG to Rec.709. Lower the exposure by **0.98 stops**. Then add a soft highlight roll-off.

The 0.98 stops are only right if the program treats **203 nits** as full white. Some programs may use another level, or tone-map the highlights for you. To check, look at a grey that is 75% in the HLG clip. It should still be about 75% after the conversion and the exposure change. If it is not, adjust the exposure until it is.

If neither works, convert the clip with [ffmpeg](#d-converting-clips-with-ffmpeg) and import the result.

### Premiere Pro (not tested)

- Use a Rec.709 sequence.
- Open **Lumetri Color > Settings**. Under **Source Clip**, tick **Preserve RGB**. This stops the automatic conversion for the clip. Then choose the `.cube` file under **Input LUT**.
- Or turn the conversion off for the whole sequence: in the same Settings tab, set **Color Setup** to **Disable Color Management**. Then apply the LUT.
- In newer versions, these settings may be in a separate **Color Management** panel.

### DaVinci Resolve (not tested)

- Open **Project Settings > Color Management**. Set **Color science** to **DaVinci YRGB**, not the "Color Managed" version. Use a Rec.709 Gamma 2.4 timeline.
- On the same page, click **Open LUT Folder**. Copy the `.cube` file into that folder. Then click **Update Lists**.
- On the Color page, right-click the first node, open **LUT**, and choose the file.
- If your project must stay colour managed, right-click the clip's thumbnail on the Color page and choose **Bypass Color Management**. Then apply the LUT.

## (f) Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Colours are faded and grey | The HDR clip is read as normal video, with no conversion | Apply the LUT, or follow section (a) |
| Far too much contrast and colour | The clip is converted twice | Use colour management or the LUT, not both. Do not add the LUT to a clip that ffmpeg already converted |
| A normal clip looks wrong with the LUT | The clip is not HLG | Check it with [ffprobe](#is-the-clip-iphone-hdr). Remove the LUT |
| Walls, floors or lights are flat white | The textbook conversion is used without the darker exposure, or the clip was overexposed when filmed | Check step 3 of section (a). Or build a darker LUT. Detail lost during filming cannot come back |
| The whole picture is too dark or too bright | The white value does not suit the clip | Build a [brighter or darker LUT](#make-it-brighter-or-darker) |
| Bands or steps in smooth areas | The project is set to 8 bits per channel | Use 16 or 32 bits per channel |
| You cannot set a colour space for the clip in After Effects | The working colour space is None | That is correct for the LUT. For section (a), set a working colour space first |
| The program does not accept the LUT | It may not support 65-point LUTs, or the file is damaged | Rebuild it with section (c), or convert the clip with ffmpeg |
| `No module named numpy` | numpy is not installed | Run `python -m pip install numpy` |
| ffmpeg cannot open the `.cube` file | The terminal is in a different folder | Put the LUT and the clip in one folder, and open the terminal there |
| ffmpeg stops at once and says the file exists | The output file is already there | Choose a new output name, or move the old file |

## (g) Check values

These are for grey, where R, G and B are equal. They are for the white value of 400.

| HLG in | Rec.709 out |
|---|---|
| 25% | 21% |
| 38% | 32% |
| 50% | 42% |
| 60% | 52% |
| 75% | 75% |
| 85% | 89% |
| 100% | 100% |

**A quick test for the LUT in After Effects** (set up as in section (b)):

1. Make a solid with the colour R 128, G 128, B 128. That is 50% grey.
2. Add Apply Color LUT with the `.cube` file.
3. Point at the solid and read the Info panel. It should show about **108** for R, G and B on the 0 to 255 scale. That is 42%.

If the solid is right but the clip looks wrong, the LUT is fine. Look at the clip's colour settings instead.

This test does not work for section (a). A solid is not HLG footage, so it skips the HDR conversion.

All the formulas are in [HOW-IT-WORKS.md](HOW-IT-WORKS.md). Back to the [README](README.md).
