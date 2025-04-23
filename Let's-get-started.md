Seestar Stacker GUI Guide

Welcome to the Seestar Stacker! This guide explains the different controls and provides a basic workflow for stacking your Seestar S50 FITS images.
Main Window Overview

The main window is divided into two primary sections:

    Left Panel: Contains settings, processing options, progress display, and main control buttons.

    Right Panel: Displays the image preview and the histogram.

![image](https://github.com/user-attachments/assets/0b602184-e49a-481d-a431-a61b4b09156f)

(Note: Button and label text may vary depending on the language selected in the top-left corner.)
Controls and Buttons Explained
Left Panel
1. Language Selector (Top Left)

    Language/Langue: Dropdown menu to select the interface language (English or French). Settings are saved automatically when changed.

2. Stacking Tab

    Folders Group:

        Input: Displays the path to the folder containing your raw FITS images. Click Browse... (Parcourir...) to select this folder.

        Output: Displays the path where stacked images and temporary files will be saved. Click Browse... (Parcourir...) to select this folder. It will be created if it doesn't exist.

        Reference (Opt.): Optionally, specify a single FITS file to be used as the alignment reference. If left blank, the application will try to automatically select a good reference from the first 50 images in the input folder. Click Browse... (Parcourir...) to select a file.

    Stacking Options Group:

        Method: Choose the algorithm used for combining pixel values during stacking:

            mean: Simple average (fast, sensitive to outliers like satellite trails).

            median: Median value (robust to outliers, can be slightly softer).

            kappa-sigma: Average after rejecting pixels deviating significantly (controlled by Kappa) from the mean (good balance).

            winsorized-sigma: Similar to kappa-sigma, but clamps outlier values instead of rejecting them entirely.

        Kappa: (Used for kappa-sigma & winsorized-sigma) Controls how aggressively outliers are rejected/clamped. Lower values (e.g., 2.0) are more aggressive; higher values (e.g., 3.0) are less aggressive.

        Batch Size: Number of images to align and stack in memory at once. 0 attempts automatic detection based on available RAM (requires psutil). Smaller values use less RAM but might be slightly slower overall. Recommended range: 10-50, or 0 for auto. Minimum effective value is 3.

    Hot Pixel Correction Group:

        Correct hot pixels (Checkbox): Enable/disable automatic detection and correction of hot pixels in each input frame before alignment.

        Threshold: How many standard deviations above the local median a pixel must be to be considered "hot". Lower is more aggressive.

        Neighborhood: Size of the square pixel neighborhood (odd number, e.g., 3, 5, 7) used to calculate the local median for detection and replacement.

    Quality Weighting Group: (Optional)

        Enable weighting (Checkbox): If checked, images will be weighted during stacking based on calculated quality metrics. Better quality images contribute more to the final stack. If unchecked, all images contribute equally (after outlier rejection).

        Metrics: Checkboxes to select which metrics contribute to the weight:

            SNR: Signal-to-Noise Ratio estimate.

            Star Count: Relative number of stars detected (normalized score).

        SNR Exp.: Exponent applied to the SNR score. 1.0 = linear weighting, 2.0 = squared weighting (emphasizes high SNR more).

        Stars Exp.: Exponent applied to the Star Count score. 0.5 = square root weighting, 1.0 = linear weighting.

        Min Weight: The minimum relative weight an image can have (e.g., 0.1 = 10%), even if its quality scores are very low. Prevents images from having zero influence.

    Post-Processing Options Group:

        Cleanup temporary files... (Checkbox): If checked, intermediate files (like individual aligned images) created during processing will be deleted automatically after the final stack is successfully created. Recommended to keep checked unless debugging.

3. Preview Tab

(Note: All settings in this tab affect the live preview display only and the optional PNG/JPG save. They do NOT change the pixel data saved in the final stacked FITS file.)

![image](https://github.com/user-attachments/assets/2aed1dfa-eb5b-400b-b7d8-653831b2641e)

    White Balance (Preview) Group:

        R Gain:, G Gain:, B Gain: Sliders and spinboxes to adjust the Red, Green, and Blue channels for the preview image.

        Auto WB Button: Attempts to automatically calculate white balance gains based on the current preview image data.

        Reset WB Button: Resets R, G, B gains back to 1.0.

    Stretch (Preview) Group:

        Method: Selects the histogram stretching function for the preview: Linear, Asinh (good for nebula), Log (Logarithmic).

        Black:, White: Sliders and spinboxes to set the black point and white point for the stretch. Values below "Black" become black, values above "White" become white (in the preview). Can also be adjusted by dragging lines on the histogram.

        Gamma: Slider and spinbox to apply a gamma correction (adjusts mid-tones) after the main stretch. 1.0 = no change.

        Auto Stretch Button: Attempts to automatically set the Black and White points based on the current preview image data.

        Reset Stretch Button: Resets stretch method to default (Asinh), black/white points, and gamma to 1.0.

    Image Adjustments Group: (Applied after stretch and white balance)

        Brightness:, Contrast:, Saturation: Sliders and spinboxes for final preview appearance tweaks.

        Reset Adjust. Button: Resets Brightness, Contrast, and Saturation to their defaults (1.0, 1.0, 1.0).

4. Progress Area (Bottom Left)

    Progress Bar: Shows the overall estimated progress based on files processed vs. total queued.

    ETA: Estimated Time Remaining until all queued files are processed.

    Elapsed: Time elapsed since the "Start" button was pressed.

    Remaining: Shows (Files left in queue) / (Total files added to queue).

    Additional: Shows the number of extra folders added via the "Add Folder" button that are still waiting to be processed.

    Aligned: Shows the count of images successfully aligned so far.

    Log Area: Displays detailed status messages, warnings, and errors during processing.

        Copy Button: Copies the entire content of the log area to the clipboard.

5. Main Control Buttons (Bottom Left)

    Start Button: Begins the alignment and stacking process using the current settings. Disabled while processing.

    Stop Button: Requests the processing to stop gracefully after the current file/batch step finishes. Disabled when not processing.

    Add Folder Button: Allows selecting an additional folder containing FITS images to be added to the processing queue. Can be used before starting or during processing. Useful for adding data captured over multiple sessions to the same stack.

    Open Output Button: Opens the selected "Output" folder in your system's file explorer (e.g., Windows Explorer, macOS Finder). Enabled only when an output folder is set and processing is not active.

Right Panel
1. Preview Area

    Displays the currently loaded image (either the first input image, the reference image if selected, or the progressively built stack).

    Interaction:

        Zoom: Use the mouse scroll wheel.

        Pan: Click and drag with the left mouse button.

    Overlays:

        Stack Info (Top Right): Shows Img: #Stacked / #Total | Batch: #Current / #Total during processing.

        Image Info (Not shown in screenshot, appears on left): When a stack is displayed, metadata like Object, Exposure, Temp, etc., are shown if available in the FITS header.

![image](https://github.com/user-attachments/assets/a142d278-8cc4-4ce4-a3e7-396d7b168fd2)
2. Histogram Area

    Displays the histogram of the preview image data (after white balance but before the final stretch/gamma/BCS adjustments). Shows R, G, B channels for color images.

    Interaction:

        Adjust Black/White Points: Click and drag the vertical dashed lines (Red=Black Point, Blue=White Point) to interactively adjust the stretch.

        Zoom: Use the mouse scroll wheel while the cursor is over the histogram plot.

        Pan: Click and drag with the right mouse button.

        R Button (Reset Zoom): Resets the histogram zoom and pan to the default full view (0-1).

General Workflow

    Select Input Folder: Click Browse... next to Input: and choose the folder containing the raw Seestar FITS files you want to stack. The first image may load in the preview.

    Select Output Folder: Click Browse... next to Output: and choose or create a folder where the results (stacked image, logs, temporary files) will be saved.

    (Optional) Select Reference Image: If you have a specific high-quality image you want to use for alignment, click Browse... next to Reference (Opt.): and select it. Otherwise, leave blank for auto-selection.

    Configure Stacking Options (Stacking Tab):

        Choose your preferred stacking Method. (kappa-sigma is often a good starting point).

        Adjust Kappa if needed (usually 2.5 is fine).

        Set Batch Size (or leave at 0 for auto).

        Ensure Correct hot pixels is checked (usually recommended).

        Decide if you want to use Quality Weighting and configure its parameters if enabled.

        Ensure Cleanup temporary files... is checked unless you have a reason not to.

    (Optional) Add More Folders: If you have images from the same target spread across multiple folders (e.g., different nights), click the Add Folder button now to add them to the list of folders to be processed after the main input folder. You can also add folders while processing is running.

    Adjust Preview Settings (Preview Tab): Use the sliders and buttons under White Balance, Stretch, and Adjustments to get a pleasing view in the Preview Area. Remember, these only affect the live preview, not the final saved FITS data. Dragging the lines on the histogram also adjusts the Black/White points.

    Start Processing: Click the Start button.

    Monitor Progress: Watch the Progress Area for status updates, ETA, and any warnings/errors in the log. The preview image will update periodically showing the intermediate stack.

    (Optional) Add More Folders During Processing: If needed, you can still use the Add Folder button while the process runs.

    Processing Complete: Wait for the "Processing Finished" message. The final stacked image (e.g., stack_final_kappa-sigma.fit) and a preview PNG will be in your output folder.

    Review Results: Click the Open Output button to easily navigate to the output folder and view your stacked image.

Note on GPU Acceleration

The application can optionally use an NVIDIA GPU (via CUDA) for faster processing, primarily for stacking. This requires specific NVIDIA drivers, the CUDA Toolkit, and manual installation of the correct cupy-cudaXXX Python package. Please see the comments in requirements.txt and the main README for details. If CUDA is not configured, the application will automatically use the CPU. Messages about "CUDA device not found" or "CuPy library not found" are normal if you haven't set up GPU acceleration.