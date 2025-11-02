# Intelligent Code Decoder

A collection of Python scripts that demonstrate robust, practical computer-vision decoding for a variety of 1D and 2D codes (PDF417, Data Matrix, Barcode, QR Code, Aztec, MaxiCode).

These scripts were created for the "AI without ML — Part 2" assessment and are designed to decode images with minimal or no manual pre-processing.

## Table of contents

- [Prerequisites](#prerequisites)
- [Quick start](#quick-start)
- [Available decoders](#available-decoders)
- [How to run](#how-to-run)
- [ZXing / Docker notes](#zxing--docker-notes)
- [Troubleshooting](#troubleshooting)
- [Contributing](#contributing)

## Prerequisites

- Python 3.8 or newer
- Docker (optional, required only for scripts that call ZXing via a Java runner/container)

All Python dependencies are listed in `requirements.txt`.

## Quick start

1. Create and activate a virtual environment (Windows PowerShell example):

```powershell
py -m venv venv
.\venv\Scripts\Activate.ps1
```

On macOS / Linux:

```bash
source venv/bin/activate
```

2. Install Python dependencies:

```bash
pip install -r requirements.txt
```

## Available decoders

Each folder contains a single script that targets a specific code type:

- `Aztech Code/` — `decode_aztech.py`
- `Barcode Code/` — `decode_barcode.py`
- `Data Matrix Code/` — `decode_data_matrix.py`
- `Maxicode Code/` — `decode_maxicode.py`
- `PDF417 Code/` — `decode_pdf417.py`
- `Qrcode Code/` — `decode_qrcode.py`

Open the script you want and check its top-level comments for any image naming or argument conventions.

## How to run

You can run a decoder either by changing into the folder or by invoking the script from the repository root. Use quotes around folder names with spaces.

Examples (PowerShell):

```powershell
# From the repository root:
python "PDF417 Code/decode_pdf417.py"

# Or change directory then run:
cd "PDF417 Code"
python decode_pdf417.py
```

If a script accepts an image path as an argument, pass the path after the script name. Otherwise, follow the script's inline instructions or rename your test image to the expected name.

## ZXing / Docker notes

Some decoders (notably PDF417) may rely on ZXing (a Java-based barcode decoding library) for more robust results. If a script uses a ZXing Java runner, the README expects:

- Docker installed and running (for the containerized runner)
- ZXing JAR(s) placed where the script expects them (check the script's comments). Common JAR names: `core-<version>.jar`, `javase-<version>.jar`.

Place the JAR files in the same folder as the script or follow the script's documented path so they can be mounted into the container at runtime.

## Troubleshooting

- Virtual environment activation fails on Windows: ensure execution policy allows running scripts (PowerShell) or run PowerShell as Administrator and adjust policy: `Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser`.
- Docker-related failures: confirm Docker Desktop is running and you can run `docker ps` successfully.
- If decoding fails for a given image, try a higher-resolution image or inspect the script's comments for pre-processing options.

## Contributing

Small improvements, bug fixes, and clearer examples are welcome. Please open an issue or a pull request with a short description of the change.

---

If you'd like, I can also:

- Add usage examples that pass an image path to each script (if they accept arguments).
- Add a minimal test harness that runs one example image through each decoder and logs results.

Tell me which of the above you want next and I'll implement it.