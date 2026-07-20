# Language Translation Tool (Python + Tkinter)

A desktop GUI app to translate text between languages.

## Features
- Enter any text, pick a **source** and **target** language
- Auto-detect source language option
- Swap source/target with one click
- Translation runs on a background thread (UI never freezes)
- **Copy** button — copies translated text to clipboard
- **Speak** button — reads the translated text aloud (offline text-to-speech)

## How it works
Uses the [`deep-translator`](https://pypi.org/project/deep-translator/) library,
which calls Google Translate's web endpoint for free (no API key required).
If you have an official Google Cloud Translation API key or Microsoft
Translator key, you can swap `GoogleTranslator` for `deep_translator`'s
`MicrosoftTranslator` or `GoogleTranslator` (API-key mode) — see the
"Using an official API key" section below.

## Setup

1. Make sure Python 3.8+ is installed.
2. Install dependencies:
   ```bash
   pip install deep-translator pyperclip pyttsx3
   ```
   - On Linux, `tkinter` may need a separate install:
     ```bash
     sudo apt-get install python3-tk
     ```
   - `pyperclip` and `pyttsx3` are optional — the app still runs without
     them, just with Copy/Speak disabled.

3. Run the app:
   ```bash
   python language_translator.py
   ```

## Using an official API key (optional)

### Microsoft Translator
```python
from deep_translator import MicrosoftTranslator
translator = MicrosoftTranslator(api_key="YOUR_KEY", target="fr")
translator.translate("Hello")
```

### Google Cloud Translation API (official, paid)
```python
from deep_translator import GoogleTranslator
# deep-translator's default GoogleTranslator already uses the free web
# endpoint. For the official paid Cloud Translation API, use google-cloud-translate:
#   pip install google-cloud-translate
from google.cloud import translate_v2 as translate
client = translate.Client()
result = client.translate("Hello", target_language="fr")
print(result["translatedText"])
```
You'd swap the `_translate_worker` method in `language_translator.py` to
call whichever backend you prefer — the rest of the UI stays the same.

## File structure
```
language_translator.py   # Main application (run this)
README.md                # This file
```
