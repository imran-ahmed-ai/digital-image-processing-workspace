# Digital Image Processing Workspace

A professional, browser-based laboratory for classical Digital Image Processing — built with vanilla HTML, CSS, and JavaScript, with **zero dependencies** and **no AI/ML models**. Every algorithm is implemented from first principles and runs locally in your browser; images are never uploaded to a server.

**▶ Live demo:** https://imran-ahmed-ai.github.io/digital-image-processing-workspace/

## Highlights

- **35 real algorithms** across 9 categories, each with its own parameters and formula
- **True full-image Algorithm Simulator** — watch processing advance across the whole image in real scan order, with the current position and kernel window highlighted
- **Real intermediate stages** — e.g. all five Canny stages (Gaussian smoothing → gradients → non-maximum suppression → double threshold → hysteresis), FFT spectrum and filtering, opening/closing intermediates
- **Pixel Matrix Viewer** — virtualized matrix with coordinates, Original/Current/Result modes, Gray/R/G/B channels, and neighbourhood highlighting
- **Mathematical inspection** — convolution multiply-accumulate, sorted median, Sobel Gx/Gy/magnitude/direction, threshold comparisons, morphology decisions, noise values with clipping, geometric inverse mapping with interpolation — all computed from your actual image, with Arabic explanations and substituted formulas
- **Pixel & region inspection** — per-pixel values, magnifier, region pixel matrix with statistics, copy and CSV export
- **History** with undo/redo and state revisiting, **Before/After** comparison slider, RGB/grayscale **histograms**
- **Flexible workspace** — resizable, collapsible, dockable panels with saved layout; responsive on desktop and phone
- Dark studio theme with a light-mode toggle; neutral canvas surround so image colours are never distorted

## Algorithm categories

| Category | Algorithms |
|---|---|
| Color Processing | RGB Channels, Grayscale, HSV, Channel Extraction |
| Image Enhancement | Brightness, Contrast, Histogram Equalization, CLAHE |
| Smoothing & Filtering | Mean, Gaussian, Median, Bilateral |
| Edge Detection | Sobel, Prewitt, Roberts, Canny, Laplacian |
| Thresholding | Binary, Adaptive, Otsu |
| Morphological Ops | Erosion, Dilation, Opening, Closing |
| Frequency Domain | Fourier Spectrum, Low-Pass, High-Pass |
| Geometric Transforms | Resize, Rotate, Translation, Affine |
| Noise Processing | Gaussian Noise, Salt-and-Pepper, Denoising |

## How it works

- One self-contained processing engine (`processImage`) powers fast execution, the Web Worker path for heavy operations, preview/apply, and the simulator — so simulation results match fast execution pixel-for-pixel.
- An optional trace channel captures real intermediate stage images only during simulation; fast execution carries no overhead.
- Playback reveals computed output in true scan order in time-budgeted chunks; per-pixel calculations are generated on demand, so large images do not exhaust memory.
- Noise uses a seeded RNG, making results reproducible and simulation comparable to fast execution.

## Run locally

Open `index.html` in any modern browser — no installation, no internet, no sign-in.

## Testing

Verified with 102 numerical tests on synthetic images: fast execution byte-identical to the pre-upgrade engine, simulation results byte-identical to fast execution (90 checks), and stage/meta truth checks (Canny stage order, opening intermediate = erosion, Otsu curve peak = chosen threshold, noise reconstruction with clipping, and more).

## Author

**Imran Ahmed** — AI student & developer interested in Machine Learning, Computer Vision, LLMs, and AI Agents.

- GitHub: [@imran-ahmed-ai](https://github.com/imran-ahmed-ai)
- LinkedIn: [Imran Ahmed](https://www.linkedin.com/in/imran-ahmed-al-qashai-783517391)

Questions or suggestions? Open an issue or reach out on LinkedIn.
