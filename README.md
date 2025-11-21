# Audio AI Toolkit

Notebook-first Audio AI toolkit — end-to-end ASR, language identification, speech translation, TTS and emotion detection with practical examples for Hindi and Kannada.

---

## Key Features
- **End-to-end examples:** Audio playback, transcription, language detection, translation, TTS and emotion/sentiment detection.
- **Notebook-first:** Fully runnable demo in `Audio_data_processing.ipynb` for quick experimentation.
- **Practical focus:** Examples and tips for Indian languages (Kannada, Hindi) and multilingual scenarios.
- **Model choices:** Uses OpenAI Whisper for ASR/translation, Hugging Face `wav2vec2` for emotion detection, and `gTTS` for TTS.

---

## One-line description
Notebook-first Audio AI toolkit — end-to-end ASR, language identification, speech translation, TTS and emotion detection with practical examples for Hindi and Kannada.

---

## Quickstart (macOS)
1. Create and activate a virtual environment:

```bash
python3 -m venv venv
source venv/bin/activate
```

2. Install typical dependencies (example):

```bash
pip install -U pip
pip install jupyterlab torch torchvision torchaudio --extra-index-url https://download.pytorch.org/whl/cpu
pip install openai-whisper transformers librosa gTTS ipython
```

3. Open the notebook:

```bash
jupyter lab /Users/user_name/Desktop/Audio/Audio_data_processing.ipynb
```

Notes: If you prefer GPU builds for `torch`, install the matching CUDA wheel from the PyTorch site.

---

## Included notebook
- `Audio_data_processing.ipynb` — step-by-step demo demonstrating these use cases:
  - Customer call sentiment analysis
  - Audio → text (YouTube, meetings)
  - Doctor dictation (healthcare)
  - Language detection & forced-language transcription
  - Hindi → English translation + TTS
  - Kannada transcription (forced language)
  - Emotion/sentiment detection from audio

Open the notebook and run cells sequentially. Replace example audio filenames with your own files (mp3/wav/m4a supported).

---

## Usage notes & tips
- **Whisper model selection:** `tiny/base/small/medium/large` trade off speed vs accuracy — use `medium` or `large` for Indian languages like Kannada for best results.
- **Forced language transcription:** When you know the language (e.g., Kannada), pass `language="kn"` and `task="transcribe"` to avoid translation.
- **Translation:** Use `task="translate"` to get translated text directly from Whisper (e.g., Hindi → English).
- **Emotion detection:** The notebook uses `ehcalabres/wav2vec2-lg-xlsr-en-speech-emotion-recognition` (Hugging Face) — ensure audio is resampled to 16 kHz when using `librosa`.
- **TTS:** `gTTS` is used for quick demos (English). For production, evaluate alternatives (Coqui TTS, Amazon Polly, Google Cloud TTS) for quality and licensing.
- **Audio sample rates:** For best compatibility, resample inputs to 16 kHz for classification models.

---


## Recommended `requirements.txt` (example)
```
whisper
torch
transformers
librosa
gTTS
ipython
jupyterlab
soundfile
```

Adjust versions depending on your environment and whether you use GPU.

---

## Contributing
- Open an issue for feature requests or bug reports.
- Send focused pull requests with clear descriptions and tests where possible.

---


