# Audio reconstruction (diffusion)

UV-managed Python 3.12+ project for experimenting with diffusion models on audio in Jupyter.

## Setup

```bash
cd audio_reconstruction
uv sync
```

Use the project interpreter in notebooks: in Jupyter, pick the kernel that uses `.venv`, or register one:

```bash
uv run python -m ipykernel install --user --name audio-reconstruction --display-name "audio-reconstruction (.venv)"
```

Start Jupyter Lab:

```bash
uv run jupyter lab
```

Place downloaded audio under `data/raw/` (ignored by git). Processed clips or exports go in `data/processed/` or `outputs/`.

## Run the package entrypoint (optional)

```bash
uv run python -m audio_reconstruction
```

## Dataset

the dataset comes from: https://github.com/karolpiczak/ESC-50?tab=readme-ov-file
