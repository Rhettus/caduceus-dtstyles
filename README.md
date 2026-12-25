# Caduceus OM-3 styles for Immage and darktable

70 styles for developing OM SYSTEM OM-3 RAW files with **AgX Default**. The collection includes 67 Caduceus film looks, two custom looks (Glacier 1842 and PtPd 1873), and a standalone OM-3 Natural profile.

Each style uses one LUT 3D module. The film LUTs already include the camera correction. **Apply one style per photo.** Choose OM-3 Natural on its own for a neutral starting point.

## Install the LUTs first

1. Download the repository using **Code → Download ZIP** and extract it, or use a shallow clone with `git clone --depth 1 https://github.com/Rhettus/caduceus-dtstyles.git` to skip older, larger LUTs. Keep both [Styles](Styles/) and [LUTs](LUTs/). Allow about 78 MB for the extracted files.
2. If you already use a LUT folder, copy the entire [Caduceus](LUTs/Caduceus/) subfolder into it. Keep the existing root setting so other LUTs continue to work.
3. Otherwise, move the extracted folder somewhere permanent and select its **LUTs** directory as the LUT root in your editor.

The editor needs to find files at these relative paths:

```text
Your LUT root/
└── Caduceus/
    ├── Glacier 1842.cube
    ├── Kodachrome 64.cube
    ├── OM-3 Natural.cube
    └── …
```

The root is the **parent** of Caduceus. The styles reference the cubes by filename. Keep the folder and filenames intact after import.

## Immage

1. Check **Preferences → Modules → 3D LUT folder** using the layout above.
2. Open the Presets panel and choose **Import**. Select the desired `.dtstyle` files in [Styles](Styles/). You can select all 70 at once.
3. Open a fresh ORF, select **AgX** and the **AgX Default** profile, then choose a film in **My Looks**. Start at 100% and adjust the Simple sliders to taste.

Use the setting that keeps the camera's exposure compensation. If an older edit looks too bright or dark, check **Compensate camera exposure** in the primary exposure module and turn it off. Existing edits may retain older defaults.

## darktable

1. In **Preferences → Processing**, set the 3D LUT root as described above.
2. In **Lighttable → Styles**, choose **Import** and select the `.dtstyle` files. Look for the **Caduceus OM-3** group.
3. Start from a scene-referred RAW development with AgX Default. Disable any other tone mapper and turn off **compensate exposure bias** in the primary exposure module to preserve the camera's EV choice.
4. Apply a style once. Use the LUT 3D module's blend opacity to vary its strength.

If a style has no effect, check that the LUT 3D module can open `Caduceus/Glacier 1842.cube` relative to the configured root. For manual use, select the cube with **sRGB** application colour space and **tetrahedral** interpolation. Avoid applying the same cube twice.

## What to expect

These styles leave the tone mapper, white balance, exposure and lens settings under your control. They reproduce colour and tone. Grain, sharpening, glow, halation and borders are separate. A JPEG already processed by the camera will give a different result from a RAW.

The 69 film styles use the AgX correction that performed best against the camera JPEGs tested. The standalone Natural style uses a newer fit that more closely matched OM Workspace Natural on eight held-out images. All 70 LUTs use a 33³ grid.

All 70 packaged styles were render-tested in Immage. Camera comparisons covered 10 Kodachrome 64 and 3 Glacier 1842 shots on the OM-3. Results may vary with other recipes, cameras, editor versions and RAW settings. The OM-1 has no separate calibration in this release.

## Credits

The film transformations were adapted from the [Caduceus for OM-3 LookLab source](https://github.com/androidfanman/caduceus-om3/tree/9fc2dc1411e15cca898654842b710dc00f3a0817/webapp) by androidfanman, based on work by cakelesscoder. This independent collection combines those transformations and custom recipes with an OM-3 calibration and packages them as styles with relative LUT paths. No camera firmware is required.

See the upstream [license](upstream/LICENSE) and [notices](upstream/NOTICE).
