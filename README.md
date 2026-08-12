Markdown
# 🎙️ Voice Cloning & Speech Synthesis with Coqui XTTS v2

An end-to-end Python application designed for zero-shot voice cloning and text-to-speech (TTS) synthesis. Powered by **Coqui TTS** and the **XTTS v2** deep learning model, this tool allows you to clone any voice using a short audio reference sample (10–30 seconds) and generate natural-sounding speech in French or multiple other languages.

---

## 📸 Overview

The core mechanism extracts speaker embeddings from a reference `.wav` file and conditions the generative model to produce new speech matching the reference speaker's vocal characteristics, pitch, and timbre.

```text
                  +------------------------+
                  |  Reference Audio (.wav)|
                  +-----------+------------+
                              |
                              v
+------------------+     +----+--------------------+     +-----------------------+
| Input Text (FR)  | --> | Coqui XTTS v2 Engine    | --> | Output Audio (.wav)   |
+------------------+     +-------------------------+     +-----------------------+
🛠️ Technical Architecture & Problem Solving
Setting up deep learning audio models on Windows environments often encounters OS-level dependencies and framework incompatibilities. This repository incorporates several key fixes:

Python Runtime Isolation: Built on Python 3.10 to bypass compatibility breakages present in Python 3.13+.

C++ Build Chain: Requires MSVC build tools to compile native Cython extensions (e.g., monotonic_align).

PyTorch Serialization Resolution: PyTorch 2.6+ enforced strict weights_only=True pickling limits that prevent loading model checkpoints. Fixed by pinning PyTorch 2.5.1.

Legacy Package Pinning: Standardized setuptools<70.0.0 to preserve pkg_resources API support and pinned transformers==4.33.3 to maintain internal model architecture bindings.

📂 Repository Structure
Plaintext
.
├── venv/                   # Isolated Python 3.10 environment (ignored by git)
├── app.py                  # Main inference execution script
├── mon_enregistrement.wav  # Input voice sample (10-30s audio reference)
├── episode_podcast.wav     # Output generated cloned audio
└── README.md               # Project documentation
🚀 Quickstart Guide
Prerequisites
Windows 10/11

Python 3.10

Microsoft C++ Build Tools (Check Desktop development with C++)

1. Environment Setup
Open PowerShell and navigate to your project directory:

PowerShell
# Create a Python 3.10 virtual environment
py -3.10 -m venv venv

# Unlock execution policy for current session & activate environment
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope Process
.\venv\Scripts\activate
2. Install Dependencies
Install pinned, compatible dependencies in order:

PowerShell
# Upgrade core packaging tools
python -m pip install --upgrade pip
pip install cython wheel "setuptools<70.0.0"

# Install compatible PyTorch stack (v2.5.1 prevents checkpoint loading errors)
pip install "torch==2.5.1" "torchvision==0.20.1" "torchaudio==2.5.1"
pip install "transformers==4.33.3"

# Install Coqui TTS framework
pip install TTS
💻 Usage
1. Prepare Reference Audio
Place a clean, noise-free audio recording (10 to 30 seconds) in the root directory and name it:
mon_enregistrement.wav

2. Configure Script (app.py)
Python
import torch
from TTS.api import TTS

# 1. Device selection (CUDA GPU if available, fallback to CPU)
device = "cuda" if torch.cuda.is_available() else "cpu"

# 2. Load XTTS v2 multilingual model
print("Loading voice cloning model...")
tts = TTS("tts_models/multilingual/multi-dataset/xtts_v2").to(device)

# 3. Execution configuration
texte_a_lire = "Bienvenue dans mon tout nouvel épisode de podcast. Ceci est un test de clonage vocal !"
fichier_voix_reference = "mon_enregistrement.wav"
fichier_sortie = "episode_podcast.wav"

# 4. Generate cloned speech in French
print("Generating audio...")
tts.tts_to_file(
    text=texte_a_lire,
    speaker_wav=fichier_voix_reference,
    language="fr",
    file_path=fichier_sortie
)

print(f"Task completed. Audio saved to: {fichier_sortie}")
3. Run Inference
Execute the script inside your active environment:

PowerShell
python app.py
Note: On the first run, type y to accept the non-commercial CPML license terms. The ~1.87 GB model weights will be cached locally for future offline executions.

⚡ Hardware Acceleration
GPU (CUDA): Highly recommended for faster-than-realtime synthesis.

CPU: Fully functional, processing time scales with text length.

📜 License & Acknowledgments
Model Licensing: Built upon Coqui XTTS v2 under the CPML (Coqui Public Model License) for non-commercial use.

Powered by Coqui TTS and PyTorch.
