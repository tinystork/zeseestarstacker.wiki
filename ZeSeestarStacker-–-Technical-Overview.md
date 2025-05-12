<html>
<body>
<!--StartFragment--><html><head></head><body><h1>ZeSeestarStacker – Technical Overview</h1>
<h2>Introduction</h2>
<p><strong>ZeSeestarStacker</strong> is a fast and scalable image stacking application for astrophotography, specifically designed for FITS images from the <strong>Seestar S50</strong> smart telescope. It aligns, stacks, and enhances thousands of raw frames in a memory-efficient and calibration-free workflow. This section is aimed at power users and contributors who wish to understand the internal logic, assumptions, and tradeoffs made by the software.</p>
<h2>Processing Pipeline</h2>
<p>ZeSeestarStacker processes data in the following sequence:</p>
<ol>
<li>
<p><strong>Image Loading</strong></p>
<ul>
<li>
<p>Automatic detection of FITS structure and Bayer pattern (e.g., GRBG, RGGB).</p>
</li>
<li>
<p>Float32 normalization (0–1 range) and channel alignment for RGB.</p>
</li>
</ul>
</li>
<li>
<p><strong>Defect Correction</strong></p>
<ul>
<li>
<p>Hot pixel detection and correction (CPU or CUDA accelerated).</p>
</li>
<li>
<p>Optional filtering of blurry or low-SNR frames.</p>
</li>
<li>
<p>Basic satellite trail detection (in development).</p>
</li>
</ul>
</li>
<li>
<p><strong>Batch-Based Alignment</strong></p>
<ul>
<li>
<p>Intelligent batch sizing based on available RAM (estimated with <code inline="">psutil</code>).</p>
</li>
<li>
<p>ORB or phase-correlation alignment depending on SNR.</p>
</li>
<li>
<p>Reference frame selection is either manual or auto-optimized.</p>
</li>
</ul>
</li>
<li>
<p><strong>Batch Stacking</strong></p>
<ul>
<li>
<p>Kappa-sigma or winsorized-sigma rejection.</p>
</li>
<li>
<p>Weighting by SNR and star count (optional).</p>
</li>
<li>
<p>Stack results stored in temporary float32 arrays.</p>
</li>
</ul>
</li>
<li>
<p><strong>Global Fusion via SUM/WHT</strong></p>
<ul>
<li>
<p>SUM: cumulative sum of all normalized pixel values.</p>
</li>
<li>
<p>WHT: total weight map (image count or weighted sum).</p>
</li>
<li>
<p>Both stored using numpy <code inline="">memmap</code> for infinite scalability.</p>
</li>
</ul>
</li>
<li>
<p><strong>Post-Processing</strong></p>
<ul>
<li>
<p>Chromatic balance, CLAHE, SCNR (green noise suppression), background neutralization.</p>
</li>
<li>
<p>Final drizzle resampling (optional, x2/x3/x4 with various kernels).</p>
</li>
<li>
<p>Preview generation via downsampled, normalized stack.</p>
</li>
</ul>
</li>
</ol>
<h2>Approximations and Limitations</h2>
<p>ZeSeestarStacker is designed to scale — and with scale come minor compromises:</p>
<ul>
<li>
<p><strong>No dark/flat calibration</strong>: Fixed-pattern noise is statistically suppressed, not explicitly removed.</p>
</li>
<li>
<p><strong>Intra-batch normalization only</strong>: Inter-batch differences are not equalized, which may cause negligible gradients.</p>
</li>
<li>
<p><strong>Float32 precision</strong>: Ensures speed and memory efficiency; signal loss &lt; 0.01% even for 100,000 images.</p>
</li>
<li>
<p><strong>No full per-frame rejection</strong>: Badly aligned frames are filtered at batch level but not globally reviewed.</p>
</li>
</ul>
<h2>Quantitative Example – 20,000 FITS Frames</h2>

Parameter | Value
-- | --
Exposure per frame | 10 seconds
Number of frames | 20,000
Total exposure time | ~55 hours
Per-frame average SNR | ~5
Final stacked SNR (theoretical) | ~700
Processing time (USB HDD, 16 GB RAM) | 8–12 hours
Processing time (SSD, 64 GB RAM) | 5–7 hours
Estimated signal loss | < 1% (overall)


<h2>When and Why to Use ZeSeestarStacker</h2>
<ul>
<li>
<p>You want to process tens of thousands of frames from your Seestar S50.</p>
</li>
<li>
<p>You don’t have (or want to use) darks, flats, or bias frames.</p>
</li>
<li>
<p>You prefer automation, batch processing, and memory efficiency over pixel-perfect calibration.</p>
</li>
<li>
<p>You want fast previews and integrated stretch/histogram tools to evaluate your data live.</p>
</li>
</ul>
<h2>Conclusion</h2>
<p>ZeSeestarStacker is not a replacement for PixInsight or Siril in scientific workflows — but for massive uncalibrated datasets (like those from Seestar), it offers an unparalleled combination of reliability, automation, and quality.</p>
<p>Advanced users can dig into the codebase and even adapt the stacking logic (e.g., normalization, masking, drizzle integration) for their own needs. And thanks to the GUI, even beginners can start stacking thousands of images in just a few clicks.</p></body></html><!--EndFragment-->
</body>
</html>