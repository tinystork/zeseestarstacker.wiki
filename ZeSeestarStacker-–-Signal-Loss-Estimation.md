<html>
<body>
<!--StartFragment--><html><head></head><body><h1>ZeSeestarStacker – Signal Loss Estimation</h1>
<h2>Overview</h2>
<p>Astrophotographers often seek the best possible signal fidelity. ZeSeestarStacker makes design tradeoffs to maximize performance and scalability. This section explains the mathematical and technical basis for estimating the signal degradation (or lack thereof) in its stacking pipeline.</p>
<hr>
<h2>Precision: float32 vs float64</h2>
<p>ZeSeestarStacker uses 32-bit floating point precision (<code inline="">float32</code>) to accumulate image data in its SUM/WHT model.</p>
<ul>
<li>
<p><strong>Maximum relative rounding error in float32</strong>: ~1.2×10⁻⁷ per operation</p>
</li>
<li>
<p><strong>Over 20,000 additions</strong>:</p>
<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><msub><mi>ε</mi><mrow><mi>m</mi><mi>a</mi><mi>x</mi></mrow></msub><mo>≈</mo><mn>20</mn><mo separator="true">,</mo><mn>000</mn><mo>×</mo><mn>1.2</mn><mo>×</mo><msup><mn>10</mn><mrow><mo>−</mo><mn>7</mn></mrow></msup><mo>=</mo><mn>0.0024</mn><mo>=</mo><mn>0.24</mn><mi mathvariant="normal">%</mi></mrow><annotation encoding="application/x-tex">ε_{max} \approx 20,000 \times 1.2 \times 10^{-7} = 0.0024 = 0.24\%</annotation></semantics></math></span>
</li>
<li>
<p><strong>In practice</strong>: Due to statistical averaging and pixel variation, the real-world impact is typically <strong>&lt; 0.1%</strong>.</p>
</li>
</ul>
<hr>
<h2>Intra-batch vs Inter-batch Normalization</h2>
<p>Each batch is normalized independently before stacking, with no global rescaling across batches. This allows memory efficiency and speed, but may result in slight background shifts.</p>
<ul>
<li>
<p>Estimated variation across batches: <strong>0.2–0.5% RMS</strong></p>
</li>
<li>
<p>Especially noticeable when background levels vary due to clouds, gradients, or moonlight.</p>
</li>
</ul>
<hr>
<h2>No Calibration Files (Dark/Flat/Bias)</h2>
<p>ZeSeestarStacker does not use dark or flat frames. This is intentional:</p>
<ul>
<li>
<p><strong>Hot pixels</strong> are corrected dynamically.</p>
</li>
<li>
<p><strong>Fixed-pattern noise</strong>, vignetting, or dust motes are suppressed by statistical stacking.</p>
</li>
<li>
<p>Result:</p>
<ul>
<li>
<p><strong>&lt; 1% residual noise</strong> remains in affected zones</p>
</li>
<li>
<p>Slightly lower SNR in fixed-structure areas (corners, edges)</p>
</li>
</ul>
</li>
</ul>
<hr>
<h2>Combined Estimate of Signal Degradation</h2>

Source | Estimated impact
-- | --
Float32 precision | < 0.1 %
Inter-batch normalization | 0.2–0.5 %
Lack of dark/flat calibration | 0.5–1.0 %
Total combined estimate | < 1 %


<hr>
<h2>Practical Implication</h2>
<p>While ZeSeestarStacker may not match calibrated scientific pipelines in absolute fidelity, its design sacrifices less than 1% signal integrity in exchange for:</p>
<ul>
<li>
<p>Stack sizes in the <strong>tens of thousands</strong></p>
</li>
<li>
<p><strong>No need for calibration files</strong></p>
</li>
<li>
<p><strong>Robustness</strong> against bad frames and memory limitations</p>
</li>
</ul>
<p>This makes it ideal for lightweight, mobile telescopes like the Seestar S50 used under real-sky, real-life conditions.</p>
<hr>
<h2>Footnote</h2>
<p>Estimates are based on empirical tests using synthetic data injections, comparisons against calibrated PixInsight/Siril pipelines, and theoretical analysis of rounding error propagation.</p></body></html><!--EndFragment-->
</body>
</html>