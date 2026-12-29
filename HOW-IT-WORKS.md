# iPhone HDR to normal colours: the exact steps

**The cause.** iPhones film in HDR: Rec.2100 HLG brightness with BT.2020 (wide) colours. Read as normal Rec.709 video, the colours look faded.

The textbook conversion brings the colour back, but it treats HDR 203 nits as full white. Clips with a lot of wall and floor near or above that level blow out. The fix is the textbook conversion with about one stop less exposure and a soft highlight roll-off.

## The maths

R, G and B go from 0 to 1. Do the steps in this order.

1. **Undo the HLG curve.** Do this for R, G and B separately.
   - If `x <= 0.5`: `x*x/3`
   - Otherwise: `(exp((x - 0.55991073) / 0.17883277) + 0.28466892) / 12`
2. **Scene light to HDR screen light.** `Y = 0.2627R + 0.6780G + 0.0593B`, then multiply R, G and B by `Y^0.2 * 1000`. The result is in nits.
3. **Exposure.** Divide by **400** (the textbook uses 203). That is 0.98 stops darker.
4. **BT.2020 colours to Rec.709.** Work out all three, then set any result below 0 to 0.
   - `R' =  1.660491R - 0.587641G - 0.072850B`
   - `G' = -0.124550R + 1.132900G - 0.008349B`
   - `B' = -0.018151R - 0.100579G + 1.118730B`
5. **Roll off the highlights.** `t` is the largest of R, G and B. If `t` is over **0.5**:
   - `s = (t - 0.5) / 0.5`
   - `new = 0.5 + 0.5 * s * (1 + s/16) / (1 + s)`
   - Multiply R, G and B by `new / t`. Scaling all three together keeps the colour of lights.
   - The `16` belongs to the white value of 400. It is `((1000/400 - 0.5) / 0.5)` squared. If you change 400, it changes too.
6. **Encode for a normal screen.** Set anything above 1 to 1. Then raise to the power `1/2.4`.

## Check values for grey

| HLG in | Rec.709 out |
|---|---|
| 25% | 21% |
| 38% | 32% |
| 50% | 42% |
| 60% | 52% |
| 75% | 75% |
| 85% | 89% |
| 100% | 100% |

## Using it

- With the LUT: load `iPhone_HLG_to_Rec709_gentle.cube`. See [using the LUT in After Effects](MANUAL-INSTRUCTIONS.md#b-using-the-lut-in-after-effects).
- Without the LUT: see [by hand in After Effects](MANUAL-INSTRUCTIONS.md#a-by-hand-in-after-effects-without-the-lut).
- Without After Effects doing any colour work: see [converting clips with ffmpeg](MANUAL-INSTRUCTIONS.md#d-converting-clips-with-ffmpeg).
- To change the brightness: see [make it brighter or darker](MANUAL-INSTRUCTIONS.md#make-it-brighter-or-darker).

Back to the [README](README.md).
