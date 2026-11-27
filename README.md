# Logo Vectorizer

A Python application for preparing raster logos for custom rugs and mats. It converts JPG, PNG, and WEBP images into SVG/PDF assets and generates visual mockups and PDF production sheets.

## Features

- Background cleanup, noise reduction, and color quantization.
- VTracer presets for tufted rugs, geometric logos, silhouettes, and layered designs.
- Color palette editing to match available materials.
- SVG and PDF export.
- Rug mockups with dimensions, material, and border options.
- Production sheets with color swatches and specifications.
- A Streamlit interface and a CLI for individual images or batches.

## Stack

Python, Streamlit, OpenCV, Pillow, NumPy, VTracer, ReportLab, and resvg-py.

## Run locally

Requires Python and pip. From the repository root:

```sh
pip install -r requirements.txt
streamlit run app.py
```

Open the local address printed by Streamlit, normally `http://localhost:8501`.

On Windows, the repository also includes `Iniciar_Vectorizador.bat`.

## Command-line examples

```sh
python vectorizar.py my_logo.jpg
python vectorizar.py my_logo.png --colores 4 --cliente "Demo"
python vectorizar.py ./sample_logos/ --fondo auto --pdf --ficha
```

## Project structure

- `app.py`: interactive Streamlit interface.
- `vectorizar.py`: command-line entry point.
- `core/preprocessor.py`: image cleanup and color reduction.
- `core/vectorizer.py`: vectorization presets and VTracer integration.
- `core/exporter.py`: SVG/PDF and production-sheet export.
- `core/mockup.py`: rug mockup generation.

## Additional documentation

[Original documentation in Spanish](README.es.md).
