**SeestarStacker - Mosaic Mode Guide

This guide explains how to use the Mosaic Mode in SeestarStacker to combine multiple overlapping image panels into a single, larger astrophotograph.

(Consider adding a striking example image of a successful mosaic here)

**1. Introduction to Mosaic Mode

Mosaic mode is designed for astrophotographers who capture a large celestial object or a wide region of the sky in several distinct, overlapping sections (panels). SeestarStacker's mosaic feature will:

Individually process each panel (if they are raw Seestar FITS files, this includes debayering, hot pixel correction, etc., based on your global settings).

Determine the precise sky position and orientation of each panel.

Align all panels to a common celestial reference frame.

Combine (drizzle) all aligned panels onto a final, large output grid, creating a seamless wide-field image.

This mode relies on accurate astrometric solutions (WCS - World Coordinate System information) for each panel to achieve a geometrically correct final mosaic.

**2. When to Use Mosaic Mode

When your target object is too large to fit in a single Seestar S50 field of view.

When you want to create a very high-resolution image of a wider sky area by combining multiple frames.

When you have a pre-planned set of overlapping images designed to cover a specific region.

**3. Accessing Mosaic Settings

To configure and enable Mosaic Mode:

In the SeestarStacker main window, locate the "Stacking" tab on the left panel.

Click the Mosaic... button. This will open the "Mosaic Options" window.

![image](https://github.com/user-attachments/assets/ed73dff1-69ce-454d-b6f3-a69a699aade9)

**4. Mosaic Options Window Explained

The "Mosaic Options" window allows you to configure how the mosaic will be processed.

**4.1. Activation

Enable Mosaic Processing Mode:

Check this box to activate mosaic mode for the current processing session.

When checked, SeestarStacker will treat the input FITS files as panels of a larger mosaic.

When unchecked, SeestarStacker will perform standard stacking (or Drizzle if "Enable Drizzle" is also checked on the main tab).

**4.2. Mosaic Alignment Method

This is a crucial setting that determines how SeestarStacker figures out the position and orientation of each of your mosaic panels.

Fast Local + WCS Fallback (Recommended):

How it works:

The first panel processed (typically the first one found in your input folder) is designated as the "anchor panel." Its precise sky position (WCS) is determined using an online astrometry.net query (requires an API key).

For subsequent panels, SeestarStacker first attempts a fast local alignment (using image feature matching - stars) to align the new panel directly to the anchor panel. This is quick and doesn't require an internet connection for every panel.

Fallback: If the fast local alignment fails for a panel (e.g., not enough matching stars, too much rotation/scale difference), SeestarStacker will "fall back" to querying astrometry.net for that specific panel to get its WCS.

Pros: Good balance of speed and accuracy. Reduces reliance on astrometry.net for every single panel.

Cons: The success of fast local alignment depends on sufficient overlap and similar star patterns between panels and the anchor. If local alignment produces a slightly inaccurate result, it can propagate.

Requires: Astrometry.net API Key (for the anchor and any fallbacks).

Fast Local Only (Strict):

How it works:

Similar to the above, the first panel is solved via astrometry.net to become the anchor.

All subsequent panels are only aligned using the fast local alignment method against the anchor.

No Fallback: If fast local alignment fails for a panel, that panel is discarded and will not be included in the final mosaic.

Pros: Fastest method if local alignment is consistently successful. Does not require an internet connection after the anchor is solved.

Cons: Less robust. If local alignment fails for any panel, it's lost. Best for high-quality data with excellent overlap.

Requires: Astrometry.net API Key (for the anchor only).

Astrometry.net per Panel (Slower):

How it works: Each panel in your input set is individually sent to astrometry.net to determine its precise WCS.

Pros: Potentially the most geometrically accurate, as each panel gets its own independent, precise astrometric solution. Less dependent on the quality of overlap for the alignment step itself (though overlap is still needed for a good final image).

Cons: Slowest method, as it requires an online query for every panel. Heavily reliant on a stable internet connection and astrometry.net's availability and processing speed. Can hit API rate limits if processing very large mosaics frequently.

Requires: Astrometry.net API Key (for every panel).

**4.3. FastAligner Tuning (for Local Alignment)

These settings fine-tune the "Fast Local" alignment part of the "Fast Local + WCS Fallback" and "Fast Local Only" modes. Adjusting these may be necessary if local alignment is failing or producing inaccurate results. (Default values are generally a good starting point).

![image](https://github.com/user-attachments/assets/f2407de6-ee17-4bcc-a29a-027de0c78f0e)

ORB Features: The target number of feature points (keypoints, typically stars) the ORB algorithm tries to detect in each image. More features can lead to more matches but can also increase processing time and noise.

Min Abs. Matches: The minimum number of raw matched features required between the panel and the anchor before attempting RANSAC (a robust model fitting algorithm).

Min RANSAC Inliers: The minimum number of feature matches that must agree with the calculated geometric transformation (after RANSAC filtering) for the alignment to be considered successful. This is a key parameter for alignment robustness. Higher values are stricter.

RANSAC Thresh (px): The maximum allowed reprojection error (in pixels) for a matched pair to be considered an inlier by RANSAC. Smaller values are stricter.

DAOStarFinder - FWHM (px): The estimated Full-Width at Half-Maximum of stars in your images, in pixels. Used by the DAOStarFinder algorithm for star detection.

DAOStarFinder - Threshold (Sigma): The detection threshold in units of standard deviations above the background. Higher values detect only brighter stars.

DAOStarFinder - Max Stars to Describe: The maximum number of detected stars for which ORB descriptors will be calculated.

**4.4. Astrometry.net API Key

API Key: This key is required if you use any mosaic alignment method that involves Astrometry.net (i.e., all of them, at least for the anchor panel).

You can obtain a free API key by creating an account at nova.astrometry.net.

Enter your key here. It will be saved for future sessions.

The key is displayed masked for privacy.

**4.5. Mosaic Drizzle Options

When "Enable Mosaic Processing Mode" is checked, the final combination of all aligned panels onto the output grid is always done using a Drizzle process. These settings control that final Drizzle combination. These are separate from the global Drizzle settings on the main "Stacking" tab, which apply only when not in mosaic mode.

![image](https://github.com/user-attachments/assets/6625c158-f7c9-425c-9109-d100115f5fdc)
Kernel: The Drizzle kernel to use for distributing flux from input pixels (of the aligned panels) to the output mosaic grid.

Square: Standard, simple kernel.

Gaussian: Smoother, can reduce blocky stars.

Point: Drops pixels onto the nearest output pixel (not generally recommended for final products).

Turbo, Lanczos2, Lanczos3: More advanced kernels that can offer better sharpness but may sometimes introduce ringing artifacts if not carefully managed. Lanczos3 is often a good general-purpose choice for sharpness but remains unsupported.

Pixfrac (Pixel Fraction): The linear fraction of an input pixel that is "shrunk" before being drizzled onto the output grid. Values are between 0.0 and 1.0.

1.0: No shrinkage, input pixels fully cover their area.

< 1.0: (e.g., 0.8, 0.6) Shrinks the input pixel. This is key to the Drizzle algorithm for recovering resolution and reducing correlated noise when you have dithered images. For mosaics where panels are already at their final resolution relative to each other, a pixfrac closer to 1.0 might be fine, or a slightly smaller value if there's very good overlap and you want to leverage Drizzle's benefits.

Fill Value: The value assigned to output pixels in the mosaic that receive no data from any input panel (e.g., "0.0" for black, or "NaN" for Not-a-Number).

Low WHT Mask (%): (WHT = Weight) After Drizzle, this threshold is applied to a smoothed version of the final weight map. Pixels in the final science image where the smoothed weight is below this percentage of the maximum smoothed weight will be set to the fill value (or black). This helps to clean up noisy/low-signal edges of the mosaic where few panels contributed. Set to 0 to disable. (e.g., 1-5% can be a good starting point).

**4.6. Buttons

OK: Saves the current mosaic settings and closes the window. These settings will be used if you start processing with "Enable Mosaic Processing Mode" active.

Cancel: Discards any changes and closes the window.

**5. Preparing Your Image Data

Overlap: Ensure your individual panels have sufficient overlap (e.g., 20-30% ) for reliable alignment, especially for local alignment methods.

Consistency: Try to capture all panels with similar exposure, gain, and sky conditions for a more uniform final mosaic.

Input Folder: Place all FITS files for a single mosaic project into one input folder. SeestarStacker will scan this folder. (Support for adding multiple folders for a single mosaic run may vary or be a future feature).

**6. Running the Mosaic Process

Select your main input folder containing all mosaic panels.

Define your output folder.

Open Mosaic... options, enable "Enable Mosaic Processing Mode," and configure your desired alignment method and Drizzle parameters. Enter your API key if needed. Click "OK."

Review your global stacking options (hot pixel correction, quality weighting if you want it applied before panel alignment, etc.) on the main "Stacking" tab. Note that for mosaic mode, the final combination always uses Drizzle with the parameters from the "Mosaic Options" window.

Click the Start button on the main GUI.

SeestarStacker will then:

Process the anchor panel (if using a local alignment method).

Process each subsequent panel, attempting alignment based on your chosen method.

Once all panels are processed and their WCS/transformations are known, it will calculate an optimal output grid for the entire mosaic.

Finally, it will Drizzle all aligned panel data onto this final grid.

The result will be saved in your output folder (e.g., stack_final_mosaic_drizzle.fit and a .png preview).

**7. Tips and Troubleshooting

Astrometry.net Failures:

Ensure your API key is correct.

Check your internet connection.

Astrometry.net can sometimes be slow or temporarily unavailable.

Ensure your images have enough stars and are not too out of focus or trailed.

The "Scale Est. (arcsec/pix)" in the AstrometrySolver (used internally) is an important hint for Astrometry.net. If your Seestar FITS headers are missing focal length or pixel size, this estimation might be off.

Fast Local Alignment Failures / Poor Results:

Overlap: Insufficient overlap is a common cause.

Rotation/Scale: Too much rotation or scale difference between panels and the anchor can make feature matching difficult.

Star Quality: Very few stars, or very bloated/trailed stars, will hinder feature detection.

Parameters: Experiment with the "FastAligner Tuning" parameters:

Try increasing Min RANSAC Inliers (e.g., to 4 or 5) to demand more reliable transformations. This might cause more panels to use the WCS fallback, which can be good if the local alignment was poor.

Adjust RANSAC Thresh (px).

Ensure DAOStarFinder - FWHM (px) roughly matches your typical star size.

"Ghosting" or Misalignments in Final Mosaic:

This usually points to inaccuracies in the WCS solution of one or more panels, or an imprecise local alignment.

Using "Astrometry.net per Panel" is often the most robust way to get good geometry, albeit slower.

If using "Fast Local + WCS Fallback," check the rapport_alignement_mosaique.txt (if generated) to see which panels used FastAligner vs. WCS Fallback. This can help identify if FastAligner is the source of a particular misalignment.

Edges of the Mosaic:

The "Low WHT Mask (%)" in Mosaic Drizzle Options can help clean up noisy edges.

The global "Final Edge Crop (%)" (on the Expert tab) is applied after the mosaic is fully assembled and can be used for a final clean crop.
