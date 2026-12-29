# Digital Image Processing

An interactive collection of digital image processing experiments using Python,
Jupyter, OpenCV, NumPy, Matplotlib, and ipywidgets.

The repository is organized by chapter and currently includes a Chapter 3
notebook covering image enhancement and filtering techniques.

This repository follows *Digital Image Processing*, 4th Edition (DIP4E), while
drawing on the lecture material from my master's courses at Ain Shams University
(ASU). The course lectures combine concepts and examples from DIP4E with selected
material from the 3rd and 2nd editions (DIP3E and DIP2E).

## Topics

- Image negatives and linear contrast stretching
- Logarithmic and gamma transformations
- Piecewise contrast adjustment
- Histogram calculation and equalization
- Histogram matching
- Local histogram enhancement
- Edge detection and derivative filters
- Order-statistics filters
- Laplacian, unsharp masking, and high-boost filtering
- Correlation and convolution

## Project Structure

```text
.
├── Ch.03/
│   ├── main.ipynb       # Interactive Chapter 3 experiments
│   ├── formulas.md      # Formulas as implemented in the notebook
│   ├── textbook_formulas.md # Textbook-style Chapter 3 formulas
│   ├── cameraman.jpg    # Example image
│   └── input_image.png  # Example image
├── Ch.04/
│   ├── main.ipynb       # Chapter 4 notebook
│   └── textbook_formulas.md # Textbook-style Chapter 4 formulas
├── pyproject.toml       # Python dependencies
└── uv.lock              # Reproducible dependency lockfile
```

The notebook also uses images from the
[DIP 3rd Edition image collection](https://www.imageprocessingplace.com/root_files_V3/image_databases.htm).
Place the original images in the location expected by the corresponding notebook
code before running cells that load them.

## Requirements

- Python 3.10 or newer
- [uv](https://docs.astral.sh/uv/)

## Getting Started

Clone the repository and install the project dependencies:

```bash
git clone https://github.com/abdoei/DIP.git
cd DIP
uv sync
```

Launch Jupyter Lab:

```bash
uv run jupyter lab
```

Open `Ch.03/main.ipynb`, choose the `Python 3 (ipykernel)` kernel, and run the
cells from top to bottom.
