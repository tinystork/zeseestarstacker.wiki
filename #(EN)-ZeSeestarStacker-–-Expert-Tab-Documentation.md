# ZeSeestarStacker – Expert Tab Documentation (EN)

## Purpose of the Expert Tab

The Expert tab in ZeSeestarStacker is designed for users who wish to fine-tune or override the default image stacking pipeline. By default, all processing parameters are chosen to work well in most cases without any user intervention. However, advanced users may benefit from custom adjustments when dealing with unusual data, edge cases, or personal preferences.

**⚠️ Warning:** Changing these parameters can affect stacking quality. The default values are safe and well-tested. Proceed with caution.

                                            
![image](https://github.com/user-attachments/assets/3ceb5c60-960b-41a0-9d20-e1697af8e66b)

---

## Available Parameters

### 🔧 Hot Pixel Correction

* **Enable Hot Pixel Correction:** Whether to apply detection and correction for hot pixels.
* **Threshold (sigma):** Controls sensitivity. Higher = stricter; lower = more aggressive.
* **Neighborhood size:** Size of the local region used for detecting pixel anomalies. Must be odd.

### 🌈 Chromatic Balance

* **Enable Chroma Correction:** Toggles automatic chromatic adjustment on mosaic borders or stacking seams.
* **Blur Radius:** Controls smoothing for transitions across seams.
* **Border Size:** How far into the image borders the chromatic analysis is applied.
* **Blue/Red Factor Range:** Clips excessive color correction. Helps prevent artifacts.

### 🪄 Background Neutralization (2D Polynomial)

* **Enable Background Neutralization:** Activates automatic background flattening.
* **Grid Size:** Grid subdivision (e.g. 16x16) used for polynomial fitting.
* **Low/High Percentiles:** Control sensitivity to dark/light gradients.
* **Std Dev Factor:** Aggressiveness in background detection (higher = less aggressive).
* **Gain Limits:** Prevent overcorrection (useful for vignetting).

### 🧪 SCNR (Selective Color Noise Reduction)

* **Enable Final SCNR (Green):** Applies final green-channel noise suppression.
* **Amount:** Intensity of green removal (0.0 to 1.0).
* **Preserve Luminosity:** Maintains image brightness when removing green noise.

### ✂️ Edge Cropping

* **Crop Percent:** Percentage to remove from each edge of the image, applied after stacking. Helps eliminate unstable or low-coverage borders.

### ☁️ Feathering (WHT smoothing)

* **Enable Feathering:** Smooths transitions between high and low weight zones.
* **Blur Radius:** The softness of feathered edges.

### ⚖️ Low WHT Mask

* **Enable Low WHT Mask:** Hides areas of the image with low statistical contribution.
* **Percentile Threshold:** Threshold below which WHT values are suppressed.
* **Soften Radius:** Soft transition zone for low-WHT masking.

---

## Best Practices

* Leave all values **unchanged** unless you fully understand their impact.
* **Preview** your stack before saving to evaluate the effects of expert settings.
* If your final image shows color halos or gradients, adjust **Chroma** and **Background Neutralization**.
* Use **Feathering** or **Cropping** to remove edge artifacts from large mosaics or partial overlaps.

## Notes

* All expert settings are saved per session.
* GUI provides tooltips for each parameter.
* Some options may not apply depending on stacking mode (e.g., drizzle).

---

## Summary

The Expert tab gives advanced control over image correction and combination steps. If used responsibly, it can help recover faint structures, fix difficult data, and polish your final stacked images. However, improper use may degrade results — adjust with care!


