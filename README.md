# Speech Recognition & Audio Processing (Python)

## Project Description

This project demonstrates a complete speech processing workflow in
Python including audio loading, visualization, preprocessing,
speech‑to‑text transcription, evaluation metrics, batch transcription,
and text‑to‑speech generation.

The goal is to understand how raw audio signals can be transformed into
meaningful text using both traditional APIs and modern deep learning
models.

------------------------------------------------------------------------

## Key Concepts

### Audio Signal

Audio is represented as numerical amplitude samples over time.

### Sample Rate

Number of samples captured per second (Hz). Common values: - 16000 Hz --
speech recognition - 44100 Hz -- music / CD quality

### Waveform

Visualization of audio amplitude over time.

### Spectrogram

Shows how frequencies change over time using color intensity.

### STFT (Short Time Fourier Transform)

Transforms audio from time domain to time‑frequency domain.

### Pre‑Emphasis Filtering

Boosts higher frequencies to improve speech clarity and reduce
low‑frequency noise.

### Speech Recognition

Process of converting spoken language into written text.

### Whisper AI

Transformer‑based speech recognition model from OpenAI capable of
accurate multilingual transcription.

### Word Error Rate (WER)

WER = (Substitutions + Insertions + Deletions) / Total Words

### Character Error Rate (CER)

Character‑level version of WER.

### Text‑to‑Speech

Converts written text into synthetic speech audio.

### FFmpeg

Multimedia framework required by Whisper to process audio files.

------------------------------------------------------------------------

## Project Structure

speech-recognition-project/ │ ├── README.md ├──
speech_recognition_notebook.ipynb │ ├── audio/ │ ├── speech_01.wav │ ├──
filtered_speech_01.wav │ └── output.wav │ ├── recordings/ │ ├──
recording_01.wav │ ├── recording_02.wav │ └── ... │ └──
transcriptions.csv

------------------------------------------------------------------------

# Prerequisites & Installation — Speech Recognition Project

This section lists **complete, in-depth prerequisite steps** and installation commands for all libraries and external tools required by the project you provided (based on the transcript). Follow the steps closely for Windows, macOS, or Linux. Use a Conda environment for best reproducibility.

---

## 0. Recommended system & Python version
- **OS**: Windows 10/11, macOS, or Linux (Ubuntu/Debian tested)
- **Python**: **3.9** or **3.10** (recommended). Newer 3.x versions may work but test compatibility.
- **Memory**: If you plan to run larger Whisper models (medium/large), use a machine with ≥16 GB RAM (or GPU with sufficient VRAM).
- **GPU (optional)**: NVIDIA CUDA-capable GPU for accelerated Whisper inference.

---

## 1. Create & activate environment (Conda recommended)
Open Anaconda Prompt (Windows) or Terminal (macOS/Linux).

```bash
# create a conda environment (Python 3.10 recommended)
conda create -n speech_env python=3.10 -y
# activate it
conda activate speech_env
```

If you prefer venv (macOS/Linux / Windows PowerShell):
```bash
python -m venv venv
# macOS / Linux
source venv/bin/activate
# Windows (PowerShell)
venv\Scripts\Activate.ps1
# Windows (cmd.exe)
venv\Scripts\activate.bat
```

**Tip:** confirm which environment is active by checking your prompt (should show `(speech_env)` or similar).

---

## 2. Upgrade pip, setuptools, wheel (important)
Run inside your activated environment:
```bash
pip install --upgrade pip setuptools wheel
```

This helps avoid wheel/build errors for some packages (e.g., librosa dependencies).

---

## 3. Install core Python audio & utility libraries
Install main Python packages required by the notebook and pipeline. Run these commands inside the activated environment (they are split so you can inspect output/errors).

```bash
pip install numpy
pip install matplotlib
pip install librosa
pip install soundfile    # libsndfile backend used by librosa
pip install scipy        # sometimes required by librosa
```

Notes:
- **librosa** pulls several dependencies (numba, audioread, resampy). In conda environments many users prefer `conda install -c conda-forge librosa` for more stable binaries:
```bash
conda install -c conda-forge librosa
```

---

## 4. Install SpeechRecognition (Google Web Speech API wrapper)
The package name is **SpeechRecognition** (case-sensitive); **do not** insert spaces.
```bash
pip install SpeechRecognition
```

This library allows calling free Google Web Speech (online) via `recognize_google()` and also supports other engines.

---

## 5. Install evaluation metrics (JiWER)
The transcript referenced a metrics library (“Guo” incorrectly — the package used is **jiwer**):
```bash
pip install jiwer
```

Use `jiwer` to compute WER (Word Error Rate) and CER (Character Error Rate).

---

## 6. Install visualization & notebook helpers
```bash
pip install ipython jupyterlab jupyterlab_widgets
# or for classic notebook
pip install notebook ipywidgets
```

`IPython.display.Audio` and widgets help play audio in the notebook.

---

## 7. Install text-to-speech (gTTS)
Google Text-to-Speech to convert text → audio:
```bash
pip install gTTS
```

---

## 8. Install Sound I/O extras & optional helpers
```bash
pip install pydub  # optional: easier audio conversions/manipulation
pip install librosa-display  # optional helper packaging (not always necessary)
```

Note: `pydub` may require `ffmpeg` to be installed system-wide (see FFmpeg section).

---

## 9. Install PyTorch (REQUIRED before Whisper)
**Important:** install PyTorch *before* installing `openai-whisper` to ensure compatibility and that the correct binary wheels are available, especially for GPU builds.

1. Open https://pytorch.org/get-started/locally/
2. Under **Start Locally** select:
   - Stable (recommended)
   - Your OS (Windows / macOS / Linux)
   - Package: **Pip** (or Conda if you prefer the conda command)
   - Language: Python
   - Compute Platform: choose **CUDA** version if you have an Nvidia GPU (e.g., CUDA 11.8), otherwise choose **CPU**

3. Copy the generated command and run it. Example CPU-only pip install:

```bash
pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cpu
```

Example GPU (CUDA 11.x) — replace with the exact command from the PyTorch site for your CUDA version, e.g.:
```bash
pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu118
```

Verify PyTorch:
```bash
python -c "import torch; print(torch.__version__); print('CUDA available:', torch.cuda.is_available())"
```

---

## 10. Install FFmpeg (system dependency for Whisper & audio conversion)
Whisper uses FFmpeg to read/convert audio. Install system ffmpeg and ensure it is on your PATH.

### Windows (install Chocolatey first if needed)
If you do not have Chocolatey, install it using an **Administrator** PowerShell (follow the official site instructions):
```powershell
# (run in Admin PowerShell) Chocolatey installation (official snippet):
Set-ExecutionPolicy Bypass -Scope Process -Force; `
[System.Net.ServicePointManager]::SecurityProtocol = [System.Net.ServicePointManager]::SecurityProtocol -bor 3072; `
iex ((New-Object System.Net.WebClient).DownloadString('https://community.chocolatey.org/install.ps1'))
```

Then install FFmpeg via Chocolatey:

```powershell
choco install ffmpeg -y
```

### macOS (Homebrew)
If you don't have Homebrew, install it (one-time):
```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

Then install ffmpeg:
```bash
brew install ffmpeg
```

### Linux (Ubuntu / Debian example)
```bash
sudo apt update
sudo apt install ffmpeg -y
```

Verify ffmpeg is on PATH:
```bash
ffmpeg -version
# or
which ffmpeg
```

If `ffmpeg` is not found after installation on Windows, restart your shell or add its install folder to PATH.

---

## 11. Install OpenAI Whisper (after PyTorch & FFmpeg)
Once PyTorch & ffmpeg are available, install Whisper itself:

```bash
pip install -U openai-whisper
```

Alternative (install directly from GitHub source):
```bash
pip install git+https://github.com/openai/whisper.git
```

Verify installation:

```bash
pip show openai-whisper
python -c "import whisper; print('models available (example):', whisper.available_models())"
```

**Note:** `openai-whisper` relies on `ffmpeg` for converting input audio to the format it needs. If transcriptions fail with ffmpeg errors, double-check step 10.

---

## 12. Optional: install Whisper’s faster dependency (whisperx) and other ASR helpers
`whisperx` or other wrappers may provide forced-alignment and timestamping. Install if needed separately, but only after Whisper and PyTorch are ready:

```bash
pip install git+https://github.com/m-bain/whisperx.git
```

---

## 13. Windows-specific: Visual C++ Build Tools (if pip wheels fail)
If you see compiler errors when installing packages (rare in conda), install Microsoft Visual C++ Build Tools:
- https://visualstudio.microsoft.com/visual-cpp-build-tools/

Then re-run pip install commands or prefer conda binaries when available.

---

## 14. Final verification & smoke tests
Run these simple checks inside the activated environment:

```bash
python --version
pip --version
python -c "import librosa, soundfile, speech_recognition, jiwer, gtts; print('libs OK')"
python -c "import torch, whisper; print('torch', torch.__version__, 'cuda available:', torch.cuda.is_available()); print('whisper OK')"
ffmpeg -version
```

Try a small Whisper transcription test (quick):

```python
import whisper
model = whisper.load_model('base')   # this will download model weights if missing
print('Model loaded')
res = model.transcribe('audio/speech_01.wav')
print(res['text'])
```

---

## 15. Helpful troubleshooting tips
- If `librosa` installation fails on pip, try `conda install -c conda-forge librosa` inside your conda env.
- If `ffmpeg` not found, open a new terminal after installation; PATH changes often require a new shell session.
- If `pip install openai-whisper` fails due to missing torch, ensure PyTorch installed first.
- For heavy Whisper models, ensure sufficient RAM/GPU memory or use smaller models (`tiny`, `base`, `small`) to start.
- If SpeechRecognition `recognize_google` throws `RequestError`, confirm you have an internet connection and Google API availability.
- Use `pip list` to inspect installed versions if debugging dependency conflicts.
- Create `requirements.txt` or `environment.yml` to freeze working versions for reproducibility.

---

## 16. Quick commands summary (copy-paste sequence -- run step-by-step)

```bash
# Create env (conda recommended)
conda create -n speech_env python=3.10 -y
conda activate speech_env

# Upgrade pip
pip install --upgrade pip setuptools wheel

# Core libs (use conda-forge for librosa if preferred)
pip install numpy matplotlib scipy soundfile
pip install librosa
pip install SpeechRecognition
pip install jiwer
pip install gTTS
pip install ipython jupyterlab

# PyTorch (SEE PyTorch SITE and pick correct command for your CUDA version)
# Example CPU-only:
pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cpu

# Install system ffmpeg (see OS instructions above)
# Then install Whisper
pip install -U openai-whisper

# Verify
pip show openai-whisper
python -c "import torch, whisper; print(torch.__version__); print('cuda:', torch.cuda.is_available())"
ffmpeg -version
```

------------------------------------------------------------------------

## What This Project Demonstrates

Audio Processing - Loading audio files - Inspecting sample rate -
Visualizing waveforms - Generating spectrograms

Speech Recognition - Using SpeechRecognition library - Google Web Speech
API transcription

Evaluation Metrics - Word Error Rate (WER) - Character Error Rate (CER)

Noise Handling - Pre‑emphasis filtering - Spectrogram comparison

Deep Learning Speech Models - Using OpenAI Whisper - Comparing model
sizes - Language detection

Batch Processing - Transcribing multiple audio files automatically

Data Storage - Exporting results to CSV

Text‑to‑Speech - Generating speech from text using gTTS

------------------------------------------------------------------------

## Final Outcome

This project builds a full speech AI pipeline:

Audio → Visualization → Preprocessing → Speech Recognition → Evaluation
→ Batch Processing → Text‑to‑Speech

Applications include:

Voice assistants\
Meeting transcription\
Podcast indexing\
Accessibility tools\
Voice interfaces
