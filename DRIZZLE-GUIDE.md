# SeestarStacker - Drizzle Mode Guide

This guide explains how to use the Drizzle mode in SeestarStacker. Drizzle is a sophisticated image reconstruction technique, originally developed for the Hubble Space Telescope, that can improve the resolution and signal-to-noise ratio of your final stacked image, especially if your original data is undersampled or if you have employed a dithering pattern during capture.

## 1. Introduction to Drizzle

When you capture an image, the telescope's optics and the camera sensor discretize the incoming light onto a grid of pixels. If the optical resolution of your telescope is finer than what your pixel grid can capture (i.e., your image is undersampled), details can be lost or appear blocky.

Drizzle works by "shrinking" each input pixel (from your individual subframes) to a smaller "drop" and then "drizzling" these drops onto a finer output grid. By combining many dithered (slightly offset) input frames, Drizzle can reconstruct details that were originally spread across multiple pixels in the raw data.

_Key Benefits of Drizzle:_

Improved Resolution: Can reveal finer details than a standard stack if the data is undersampled.

Reduced Correlated Noise: Effective at minimizing the impact of fixed-pattern noise or defects if images are well-dithered.

Better Star Shapes: Can lead to rounder, more natural-looking stars.

When is Drizzle Most Effective?

When your imaging system undersamples the sky (common with short focal length telescopes and/or larger pixels).

When you have a sufficient number of well-dithered subframes (e.g., 20+). Dithering (small, random pointing shifts between exposures) is crucial for Drizzle to work effectively.

When your seeing conditions are good relative to your pixel scale.

## 2. Accessing Drizzle Settings

Drizzle settings are found on the main "Stacking" tab in the SeestarStacker interface, within the "Drizzle Options" section.

(Placeholder: Screenshot of the main GUI's "Stacking" tab, highlighting the "Drizzle Options" section)

## 3. Drizzle Options Explained
### 3.1. Enable Drizzle

Enable Drizzle:

Check this box to activate Drizzle processing for the current stacking session.

Important: When this is checked, the "Stacking Method" (e.g., Kappa-Sigma, Mean, Median) selected above it is used to combine pixels within each Drizzle output pixel if multiple input "drops" land there. However, the overall geometric combination of frames is governed by the Drizzle algorithm.

If unchecked, standard stacking (as per the "Stacking Method") is performed.

Note: This global "Enable Drizzle" is for standard, single-field Drizzle. If you are using "Mosaic Mode," the Drizzle process for combining mosaic panels is always active and configured within the "Mosaic Options" window.

### 3.2. Drizzle Mode

This setting determines how the Drizzle process is executed, primarily affecting memory usage and intermediate file generation.

Final:

How it works: All input images are first aligned to the reference frame. Then, all aligned images are drizzled onto the final output grid in one go (or in large internal chunks if memory is very constrained).

Pros: Conceptually simpler for the final combination step.

Cons: Can be very memory-intensive for large datasets or large Drizzle scale factors, as it might try to hold many full-resolution aligned images or intermediate Drizzle products in memory.

SeestarStacker's implementation for "Final" mode will process images in batches, create intermediate drizzled batches on disk, and then combine these intermediate batches. This helps manage memory.

Incremental (SUM/W Simulated):

How it works (Current Simulation): Input images are processed in batches. Each batch is drizzled onto the final output grid. The results of each drizzled batch (the science image and a weight map) are then accumulated. The current implementation effectively drizzles each batch and the "incremental" aspect is via accumulating these already-drizzled batches, with the final image being based on the last processed batch or a combination of these (depending on internal logic for _save_final_stack).

True Incremental Drizzle (Conceptual): A true incremental Drizzle would add each dithered input frame directly to a persistent, high-resolution Drizzle output image and weight map that are built up over time. SeestarStacker's "Incremental" mode aims to provide a Drizzle output that can be updated more frequently for preview, but its accumulation method might differ from a pure pixel-by-pixel incremental addition to a single, persistent Drizzle object.

Pros: Can be more memory efficient for the Drizzle step itself within a batch if the batches are small. Allows for previews of the Drizzled result to be updated more frequently during processing.

Cons: The quality of the "incremental" accumulation depends on how the drizzled batches are combined. If not done carefully, it might not be as robust as a "Final" Drizzle that considers all data simultaneously for the final pixel values. The current simulation might primarily show the result of the latest drizzled batch.

Which mode to choose?

"Final" is generally recommended for the best quality final output, as it allows for a global combination of all (or large chunks of) drizzled data.

"Incremental" can be useful for seeing a Drizzled preview evolve, but ensure you understand how it's accumulating the results for the final image.

### 3.3. Scale

Scale (x2, x3, x4): This is the Drizzle "scale factor." It determines how much finer the output pixel grid will be compared to the input pixel grid.

x2: Output pixels are half the linear size of input pixels (4 output pixels per input pixel area). This is a common starting point.

x3: Output pixels are one-third the size (9 output pixels per input pixel area).

x4: Output pixels are one-quarter the size (16 output pixels per input pixel area).

Choosing a scale:

If your images are significantly undersampled, a higher scale (x3, x4) might reveal more detail, but requires more data and processing.

If your images are already well-sampled or oversampled, a high Drizzle scale might not offer much benefit and can even soften the image or introduce artifacts.

Start with x2 and experiment. Using too high a scale factor without sufficient, well-dithered data can result in an "empty" or noisy-looking Drizzle image.

### 3.4. WHT Threshold % (Weight Threshold)

WHT Threshold %: This parameter is used for the final output masking after the Drizzle combination is complete.

A weight map is generated during the Drizzle process, indicating how much signal (or how many "drops") contributed to each output pixel.

This threshold is applied to a smoothed version of this final weight map. Pixels in the final science image where the smoothed weight is below this percentage of the maximum smoothed weight will be set to black (or the fill value).

Purpose: It helps to clean up the edges of the Drizzled image where the coverage is low and anostly, an d can reduce "blockiness" or noise in low-signal areas.

Values: 0-100%. A value of 0 disables this masking. Small values (e.g., 10-30%) can be a good starting point. Higher values will crop the image more aggressively.

Note: This is applied after the main Drizzle combination.

### 3.5. Kernel

Kernel: The Drizzle kernel determines the shape and profile of the "drops" that are "shrunk" from the input pixels and "drizzled" onto the output grid.

Square: The original, simplest Drizzle kernel. Each input pixel contributes uniformly to a square region on the output grid. Can sometimes lead to blocky-looking stars if pixfrac is 1.

Gaussian: Uses a Gaussian profile for the drop. Can produce smoother results and rounder stars.

Point: Essentially "drops" the entire flux of an input pixel into the single nearest output pixel. Generally not recommended for preserving resolution or good S/N.

Tophat (unsupported try at your own risk)  : A circular, flat-topped drop.

Turbo(unsupported try at your own risk): An optimized kernel designed to be faster than Gaussian while giving similar results.

Lanczos2 / Lanczos3 (unsupported try at your own risk): Sharpening kernels. They can produce very sharp results but are more prone to "ringing" artifacts (dark or bright halos around sharp features) if not used carefully or if the data is noisy. Lanczos3 is generally sharper than Lanczos2.

Recommendation: Square or Gaussian are good starting points. Turbo can be a good speed/quality compromise. Use Lanczos kernels with caution and sufficient data.

## 3.6. Pixfrac (Pixel Fraction)

Pixfrac: The linear fraction to which each input pixel is "shrunk" before being drizzled. Values are between 0.01 and 1.0.

1.0: No shrinkage. The "drop" has the same size as the original input pixel.

0.8: The drop is shrunk to 80% of the original pixel's linear dimension (64% of the area).

Purpose: This is a core Drizzle parameter.

Shrinking the pixels (pixfrac < 1.0) is what allows Drizzle to separate the contributions of individual input pixels when they are dithered, thus potentially recovering resolution lost to sampling.

It also helps in rejecting cosmic rays and other small defects, as a defect in a single input pixel will affect a smaller area on the output grid.

Typical values: Often between 0.6 and 0.8 for good results, but depends on the amount of dithering and the desired outcome. If dithering is minimal, a pixfrac closer to 1.0 might be better to avoid gaps.

Experimentation is key.

## 4. Preparing Your Image Data for Drizzle

Dithering: This is the most important factor. You must dither your exposures (make small, random-seeming pointing adjustments between subframes). Without dithering, Drizzle will offer little to no benefit and can even degrade the image. The more dither positions and the more "random" they are (within a reasonable bound), the better Drizzle can reconstruct the image.

Number of Frames: More frames are generally better for Drizzle, especially if using smaller pixfrac values. Aim for at least 20-30 dithered frames, but more is often beneficial.

Alignment: SeestarStacker handles the alignment of your subframes to a common reference before the Drizzle step.

Calibration: Ensure your subframes are well-calibrated (darks, flats if applicable, though Seestar often handles this internally to some extent).

## 5. Running the Drizzle Process

Ensure your input FITS files are in the selected input folder.

Define your output folder.

Go to the "Stacking" tab.

Check "Enable Drizzle".

Select your desired "Drizzle Mode," "Scale," "WHT Threshold %," "Kernel," and "Pixfrac."

The "Stacking Method" (e.g., Kappa-Sigma) will be used by Drizzle to combine flux from multiple "drops" that land on the same output grid pixel. Kappa-Sigma is often a good choice.

Click the Start button.

SeestarStacker will then:

Load and pre-process your images (debayer, hot pixel, etc.).

Align all images to a reference frame (using Astrometry.net for the reference if no WCS, then Astroalign for others).

If Drizzle Mode "Final":

Save temporary aligned images with WCS.

Process these temporary files in batches, drizzling each batch onto an intermediate grid and saving the result.

Combine all intermediate drizzled batches into the final Drizzled image.

If Drizzle Mode "Incremental (Simulé)":

Process images in batches.

Drizzle each batch.

The result of the (typically last) drizzled batch is used as the basis for the final image.

Apply post-processing (BN, CB, SCNR, Crop) as configured.

Save the final Drizzled image (e.g., stack_final_drizzle_final.fit or stack_final_drizzle_incr_sim.fit) and a PNG preview.

## 6. Tips and Output Interpretation

Processing Time: Drizzle, especially with larger scale factors, can be significantly more time-consuming and memory-intensive than standard stacking.

Output File Size: Drizzled images are larger (e.g., x2 scale = 4 times the pixels).

"Empty" or "Speckled" Look: If the Drizzled image looks very sparse, like individual points, it often means:

Not enough input frames.

Insufficient dithering.

pixfrac is too small for the amount of data/dithering.

Artifacts: Aggressive kernels (like Lanczos) or very small pixfrac with insufficient data can sometimes introduce ringing or other artifacts.

Experimentation: Drizzle parameters often require experimentation to find the optimal settings for your specific data and desired outcome. Start with x2 scale, Gaussian or Square kernel, and pixfrac around 0.7-0.8.

I hope this guide for the Drizzle mode is helpful! Let me know if you'd like any part of it expanded or clarified.