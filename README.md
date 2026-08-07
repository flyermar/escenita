# Escenita

Escenita is a single-page acting practice app built with HTML, CSS, and vanilla JavaScript. It lets you browse iconic film scenes, review the dialogue, and practice speaking two-character lines with real-time voice recognition, volume analysis, and live feedback.

## Features

- Browse a curated selection of 10 iconic film scenes (El Padrino, Star Wars, Titanic, Pulp Fiction, Matrix, Forrest Gump, El Rey Leon, Gladiador, Casablanca, La La Land)
- View scene context, characters, and dialogue preview
- Practice speaking each line with live audio feedback
- Automatic line progression based on speech pauses (volume-based detection)
- Per-actor scoring across three dimensions:
  - **Text precision** (speech recognition matching)
  - **Emotional expression** (volume variance vs. an emotion profile)
  - **Rhythm and timing** (duration ratio)
- Results screen with animated score rings, percentage bars, tailored advice, and recorded audio samples (download/playback)
- Cinematic dark theme with a golden particle background

## Project files

- `index.html` — main page structure and UI
- `assets/css/scenecraft.css` — styling
- `assets/js/scenecraft.js` — scene data, voice analysis, and interaction logic
- `.vscode/launch.json` — Chrome debug configuration

## Run locally

Open `index.html` in a browser, or serve the folder with a local web server:

```bash
python -m http.server 8000
```

Then open:

```text
http://127.0.0.1:8000/index.html
```

Alternatively, use the provided VS Code launch configuration (Chrome against `http://localhost:8080`) to debug.

## Notes

- A microphone is required for the practice flow.
- Chrome or Edge is recommended for best voice recognition support.
- The Web Speech API (`SpeechRecognition`) is used for transcription; the app also uses the Web Audio API for volume/emotion analysis.
</content>
