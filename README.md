# Color ASCII Eyes

A pair of eyes emerges one character at a time. Each frame uses 96 colors sampled from the source video to shade the skin, irises, and lashes.

Browser adaptation by [@techlif_e on Instagram](https://www.instagram.com/techlif_e/).

![Preview of the color ASCII eye animation](preview.png)

## Run offline

1. [Download start.html](https://raw.githubusercontent.com/Alksri/Color-ASCII-Eyes/main/start.html) using **Save link as**.
2. Open the saved file in a recent browser. The reveal takes five seconds, then the animation continues looping. Refresh to replay the reveal.

All 820 frames are embedded in the HTML file. Playback uses Canvas and the browser's built-in gzip decompression.

## Credits

The original Python animation, frame conversion, and source video come from [Axshatt/EyeAnimation](https://github.com/Axshatt/EyeAnimation/tree/dd2e3f4d56675109da61c0d424e808f2ca21a65c). This version adds per-character color and standalone browser playback.
