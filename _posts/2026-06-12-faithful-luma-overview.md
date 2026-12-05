---
title: Faithful Luma - post-processing fixes for Mirror's Edge
date: 2026-06-12 20:00:00 +1000
categories: [Projects, Mirror's Edge]
tags: [Faithful-Luma, mirrors-edge, shaders, ue3, post-processing]
description: >-
  Shader changes to Mirror's Edge's tone mapping, auto exposure and bloom that keeps the
  game's look and fixes what its post-processing loses.
media_subpath: /assets/img/posts/faithful-luma
pin: true
---

Mirror's Edge is mostly a blinding white city broken up by bold, saturated colours. Under the hood, the game's lighting goes well past what your screen can show, and a 2008-era post-processing chain of tone mapping, auto exposure and bloom turns all of that into a regular SDR image. The tone mapping and bloom both handle red, green and blue separately. That works fine until something gets bright. If you haven't already noticed in this game, something is always bright.

Faithful Luma is a set of modified shaders that drop in over the game's existing shaders. It leaves the game's look alone and only steps in where the original shaders throw information away. That means the highlights, the deepest blacks, the way the auto exposure settles, and what gets to bloom. Everything else - the colour grade, the gamma, the colour curves - is exactly as shipped, so below the highlights you're looking at the original image.

## What goes wrong in the original shaders

The original tone mapper clips each channel at display white, the brightest value your screen can show. When a colour gets bright enough, one channel hits that ceiling before the others and the mix between them shifts. Colours like bright orange drifts toward yellow on its way to white, blue sky drifts toward cyan, and anything brighter than white turns into the same flat white. Bloom has a similar problem where it kicks in when any single channel goes over its threshold, so a strongly coloured surface counts as bright even when it isn't and starts glowing like a lamp (Chapter 6 factory railings!).

The auto exposure adjusts brightness as you move between dark and bright areas, but it stalls 10-30% short of its target. Which side it stalls on depends on where it came from, so loading maps in a different order, or switching back to the game window, can leave the same scene at visibly different brightness. It also gets worse at higher frame rates.

The picture also never quite reaches black. A safety check in the engine's shader maths means the darkest the game can output is `#020202`.

## Summary of Faithful Luma's changes

| Area              | Original game                                                                   | Faithful Luma                                                                                       |
| ----------------- | ------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| Highlights        | Hard clip at white, so bright<br>colours flatten and drift in hue               | Untouched up to the highlights,<br>then a soft roll-off to white that<br>keeps texture and hue      |
| Whites            | Warm sunlit surfaces blow<br>out to flat white                                  | The light keeps its tint, going<br>white only when genuinely hot                                    |
| Black floor       | Bottoms out at `#020202`                                                        | True black, fixed at the cause                                                                      |
| Auto exposure     | Stops short of its target,<br>and where it lands depends<br>on history and frame rate | Same metering and per-level<br>range, settling the same way<br>every time                     |
| Bloom             | Any single bright channel<br>blooms, so painted objects glow                    | Only light brighter than white<br>blooms, in its own colour, so<br>only real light sources glow     |
| Grade and curves  | Per-channel midtone grade,<br>gamma and colour curves                           | Untouched                                                                                           |

### Highlights

The original tone mapper is a hard clip (`saturate()` on each channel). Anything at display white or brighter comes out as 255, so a wall at 1.5 times display white looks exactly like one at three times.

Faithful Luma leaves the image alone up to 80% of display white (228 out of 255 on screen), then eases into white with a soft curve, called a shoulder, that only reaches 255 at three times display white. A surface right at display white now comes out at 242 instead of 255, one at 1.5 times white at 250 and one at twice white at 252. That's enough room to keep the texture on sunlit concrete that the original flattened.

The auto exposure makes this trickier by moving the goalposts. When you look straight down at a white rooftop, the meter turns the exposure down until the sunlit concrete sits at 70-90% of white, which even the original shows fine. Tilt the camera up to the city and the darker skyline pulls the exposure back up, so the same concrete is now 1.5-2 times white and the original flattens it to 255.

No fixed shoulder works for both views, so Faithful Luma's shoulder follows the meter. The exposure shader stores each level's minimum exposure in the exposure buffer's green channel, and once the current exposure climbs past 1.25 times that minimum, the tone mapper starts the shoulder lower and lets it reach white higher up. A rooftop then looks about the same, whether it fills the view or shares it with the skyline. Note that this does darken the upper midtones in the tilted up view a little, by 14-27 out of 255 compared to the original.

### Hue

A shoulder that works on each channel separately still squeezes the brightest channel the most, so it shifts hue too, just less than the clip. Take for example a sunlit orange at (2, 0.8, 0.2), where 1 is display white. The original clips it to (1, 0.8, 0.2), which is much yellower. Faithful Luma keeps the brightest and dimmest channels from the shoulder and solves for the middle one so the hue matches the scene's, giving (0.98, 0.48, 0.20). It does this by measuring hue in [OKLab](https://en.wikipedia.org/wiki/Oklab_color_space), which is a colour space built to match how humans see colour, because matching plain RGB ratios leaves warm colours 3-7 degrees too red. Greys pass straight through, and lamps and the sun still blow out to white as all three channels climb.

A regular SDR screen can't show a colour that bright with the right hue, saturation and brightness all at once. The clip gives up hue, while Faithful Luma gives up some brightness, so sunlit orange comes out a bit darker than the original's yellowed version. It otherwise still keeps about 90% of the clip's lightness difference between the sunlit and shaded sides.

Faithful Luma keeps a little of the clip's yellowing on purpose. The artists at DICE lit and graded these levels while looking at the clipped image, so for strongly lit, saturated paint the yellowed hue is the one they signed off on. The amount depends on how much of the colour's light was above display white, since that's the part the artists only ever saw clipped. The orange from before turns about 6 degrees toward yellow, where the clip turned it 35. Colours the screen can show normally and blown out lamps aren't affected, and skies barely move, so the original's cyan skies don't come back.

Additionally, Faithful Luma also corrects for the [Bezold-Brücke](https://en.wikipedia.org/wiki/Bezold%E2%80%93Br%C3%BCcke_shift) effect, where the hue you see shifts slightly with brightness. Since the shoulder shows bright light dimmer than it really was, the hue is turned about 1.5 degrees per stop of dimming (a stop is a doubling or halving of brightness) to match how it would have looked. That's around a degree on sunlit surfaces, which you won't notice, and a couple of degrees on lamps.

### Whites

Without the clip, Mirror's Edge's whites aren't always white. The sunlight is slightly warm, so sunlit concrete comes out as a warm off-white where the original showed flat white. Faithful Luma keeps that tint, since it's the actual colour of the light. On near-white surfaces it fades as they get brighter, and they reach pure white from three times display white up.

### Black floor

At the other end, the game can output pure black just fine, but its shaders never quite get there. After gamma and the colour curves, the darkest value sits a couple of steps above zero, so you get a slightly lifted black instead of true black. This is kinda small on paper but it makes a difference in darker environments, especially on OLED displays.

![Black Floor - Before](BlackFloor_Before.webp)
_Original - note the "min" value_

This oversight turned out to be due to a single line. The engine's `Common.usf` shader redefines every `pow()` as `pow(max(abs(x), 0.0001), y)` so it never gets fed a zero, and after the game's gamma that 0.0001 comes out as 0.01, which is `#020202`. Faithful Luma swaps in a version that matches the original above that floor and runs in a straight line down to exactly zero below it, so only the darkest values (0-2 out of 255) change.

The `abs()` in that line also flips negative values back up. In levels with a shadow offset in their grade, the darkest colours can dip below zero, so they end up brighter the darker they're meant to be. Faithful Luma clamps them at zero instead.

![Black Floor - After](BlackFloor_After.webp)
_Faithful Luma - note the "min" value_

### Auto exposure

The metering, the target brightness and each level's exposure range are kept as-is since the levels were specifically tuned against them. Faithful Luma only changes how the exposure moves toward its target.

The original moves the exposure by an amount based on the square of the remaining gap, so the steps get tiny as it closes in. The exposure is stored in a 16-bit texture, and once a step is smaller than half the smallest change that texture can hold, it rounds away to nothing, which leaves the exposure stalled 10-30% short. Higher frame rates make each frame's step smaller, so it stalls even further out.

Faithful Luma works the way engines like [Unreal Engine 4.25](https://www.unrealengine.com/en-US/tech-blog/how-epic-games-is-handling-auto-exposure-in-4-25) and [Unity's HDRP](https://docs.unity3d.com/Packages/com.unity.render-pipelines.high-definition@17.6/manual/reference-override-exposure.html) do, moving the exposure at a fixed number of stops per second and easing in over the last stretch (the last 1.5 stops here). Each frame's step is at least two of those 16-bit increments and never more than the gap that's left, so it lands exactly on the target at any frame rate. A two-stop change settles in about 0.35 seconds going into light and 0.75 going into dark, and the same spot ends up at the same brightness whether you came from a dark/bright environment, or from a fresh level load.

![Auto Exposure - Before/After](AutoExposure.webp)
_Original and Faithful Luma_

### Bloom

Bloom imitates light scattering in your eye and the camera lens, which depends on how bright a light is. The original triggers it whenever any single channel is over its threshold, so a saturated colour can set it off at full strength. Runner-vision red, for example, is around (3, 0.2, 0.2). Its red channel is way over the line, but its luminance (overall brightness, weighted for how sensitive our eyes are to each channel) is only 0.8.

Faithful Luma bases bloom on luminance instead. Only the luminance above the threshold blooms, with a soft start so it doesn't snap on, and the bloom takes on each light's own colour. Lamps, screens and the sun still glow, and runner-vision red doesn't glow at all.

The bloom pass runs before exposure is applied, so it only sees raw scene brightness and can't tell how bright anything will be on screen. Faithful Luma puts the threshold where display white lands at the game's default minimum exposure. The brightest white city levels expose much lower than that, so sunlit surfaces that end up below white on screen can still cross the threshold and haze a little. The original hazed them more, and that haze is part of the shipped look anyway. In darker scenes it's the other way round, and dim lights that end up just above white on screen don't bloom. Getting it exactly right would mean passing the exposure to the bloom shader, but that's an engine change outside of the scope of what Faithful Luma targets.

![Bloom - Before/After](Bloom.webp)
_Original and Faithful Luma_

## Visual comparisons

{% include faithful-luma-slider-assets.html %}

{% include faithful-luma-slider.html scene_id="Chapter 3A" before="3A_Before.webp" after="3A_After.webp" %}
{% include faithful-luma-slider.html scene_id="Chapter 9G" before="9G_Before.webp" after="9G_After.webp" %}
{% include faithful-luma-slider.html scene_id="Chapter 8B" before="8B_Before.webp" after="8B_After.webp" %}
{% include faithful-luma-slider.html scene_id="Chapter 3B" before="3B_Before.webp" after="3B_After.webp" %}
{% include faithful-luma-slider.html scene_id="Chapter 0B" before="PB_Before.webp" after="PB_After.webp" %}
{% include faithful-luma-slider.html scene_id="Chapter 2C" before="2C_Before.webp" after="2C_After.webp" %}
