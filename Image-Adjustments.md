# rez2ans — Image Adjustments Tab (User Docs) 🎛️🧪

Welcome to the **Image Adjustments** tab — the place where you **tune the source image** before rez2ans turns it into CP437 glory.
Think of it as your **pre-flight color lab**: you’re not changing the final ANSI file directly… you’re changing what the renderer *sees*.

If your render looks:
- washed out
- too dark
- muddy
- neon-radioactive
- “why is everything GREEN??”

…this tab is where you fix it.

---

## What this tab affects (important)
These sliders typically affect the **input image processing stage**:

- They change the **working image** used for palette matching + glyph selection
- They do **not** edit your original file on disk
- They do **not** “draw” anything into the ANSI — they influence the renderer’s decisions

Rule of thumb:
> Adjustments first → then Render (F12).

---

## The core knobs (the “four horsemen”)

### 1) Brightness
Moves everything up/down.

- Too dark render? bump brightness slightly.
- Too bright / blown highlights? reduce a bit.

**Good starting zone:** ~0.90–1.10

Scene tip:
- Brightness is your “global lift.” Use it gently so you don’t nuke contrast.

---

### 2) Gamma
Changes midtones without smashing blacks/whites as hard as brightness.

- If the render feels “flat” or “muddy,” tweak gamma.
- If shadows are crushed but highlights are fine, gamma is often the move.

**Good starting zone:** ~0.95–1.05

Scene tip:
- Gamma is the secret “it suddenly reads better” slider.
- Micro moves matter. Don’t go full DJ-on-the-bass-knob.

---

### 3) Contrast
Expands/compresses differences.

- If output looks like fog → increase contrast.
- If it looks like harsh posterization → decrease contrast.

**Good starting zone:** ~1.10–1.25

Scene tip:
- Contrast helps the glyph solver find edges and structure,
  but too much contrast can force ugly color jumps in ANSI-16 land.

---

### 4) Saturation
Color intensity.

- If it looks gray and sad → increase saturation.
- If it looks like a laser tag arena → decrease saturation.

**Good starting zone:** ~0.90–1.10

Scene tip:
- ANSI has only 16 colors (plus bright variants). Over-saturation can make palette matching freak out.
- If colors are “wrong,” try *lowering* saturation before doing anything fancy.

---

## Dither / diffusion controls (the “texture engine”)
Depending on your mode (hires/hybrid/shades/tronicshade/etc), you’ll often see controls like:

### Dither amount / strength
How much “pattern” is introduced to simulate missing colors/shades.

- Low: cleaner, but can band
- High: more texture, but can sparkle/noise

Use it when:
- Smooth gradients band (increase dither)
- The output looks like pepper spray (decrease dither)

### Ordered dither (Bayer)
Some modes use ordered patterns (Bayer4/Bayer8). Ordered dither looks more “grid intentional” than random noise.

- Bayer4: more visible classic ANSI texture
- Bayer8: smoother/less obvious

---

## How to use adjustments (fast workflow)
1) Open image
2) Drag crop
3) Render once (F12) to see the baseline
4) Adjust ONE knob at a time
5) Render again (F12)
6) When it’s close, use tiny tweaks (0.02 steps feel huge)

Pro move:
- Make a preset once you find a “house look” that works for your typical sources.

---

## Common problems + fixes (the “why does it look like that??” guide)

### “Everything is too dark / crushed”
Try:
- Brightness up a touch (1.05)
- Gamma up slightly (1.02)
- Contrast down if blacks are brutal

### “Everything is washed out / no punch”
Try:
- Contrast up (1.15–1.25)
- Gamma down slightly (0.98–0.95) if midtones are too airy

### “Colors are wrong / weird ANSI swaps”
Try:
- Saturation down (0.90–0.95)
- Then use **Color Hints** (in the hints area) for problem colors (logos, skin tones)

### “Too speckly / noisy”
Try:
- Dither amount down
- Or use ANSIrez / TronicShade settle passes (depending on your mode)

### “Banding in gradients”
Try:
- Increase dither amount a bit
- If you have Bayer options, try Bayer8 for smoother texture

---

## Suggested starting presets (quick cheats)
These are safe “first try” values:

### Photo-ish sources (hybrid/tronicshade)
- Brightness: 1.00
- Gamma: 1.00
- Contrast: 1.15
- Saturation: 1.00
- Dither: moderate (don’t overcook)

### Line art / flat graphics
- Brightness: 1.00
- Gamma: 1.00
- Contrast: 1.20–1.30
- Saturation: 0.95–1.05
- Dither: low-to-medium

### Pastel-heavy images (easy to ruin in ANSI-16)
- Brightness: 1.00
- Gamma: 1.02
- Contrast: 1.10–1.15
- Saturation: 0.90–0.98
- Then add Color Hints for key pastel tones

---

## Hotkeys / reminders
- Render after changes: **F12**
- Save output: **Alt+S**
- Full reset to defaults (careful!): **Alt+R**

---

If you want, tell me what kind of images you’re feeding rez2ans (photos / pixel art / logos / scans)
and I’ll write you a mini “starter preset” for Image Adjustments + your preferred render mode.
