# Indonesian Voice Chatbot: End-to-End Speech Processing with Gemini

## Overview

An end-to-end voice chatbot that enables users to interact with an AI assistant through spoken Indonesian. The application integrates Speech-to-Text (STT), Large Language Model (LLM) processing, and Text-to-Speech (TTS) into a single workflow.

The system captures user speech, transcribes it into text using Whisper, generates a response through the Google Gemini API, and converts the generated response into spoken audio using Coqui TTS.

The application provides a browser-based interface built with Gradio for real-time interaction and testing.

## System Architecture

The application follows a sequential speech-processing pipeline:

1. **Speech Input:** Users provide voice input through the web interface.
2. **Speech-to-Text:** `whisper.cpp` processes the audio and generates a text transcription.
3. **Language Processing:** The transcribed text is sent to the Google Gemini API to generate a response in Indonesian.
4. **Text Processing:** The generated response is processed into phonetic representations when required by the TTS model.
5. **Text-to-Speech:** Coqui TTS converts the processed response into spoken audio using the Indonesian voice model.
6. **Audio Output:** The generated audio is returned to the user through the web interface.

## Key Components

- **Speech Recognition:** OpenAI Whisper, implemented through `whisper.cpp`, for converting speech into text.
- **Language Model:** Google Gemini API for understanding user input and generating contextual responses in Indonesian.
- **Speech Synthesis:** Coqui TTS with an Indonesian voice model for generating spoken responses.
- **Backend:** FastAPI for handling application endpoints and coordinating the processing pipeline.
- **User Interface:** Gradio for browser-based voice interaction and testing.

## Project Structure

```text
indonesian-voice-chatbot/
│
├── app/
│   ├── main.py             # FastAPI application and main endpoints
│   ├── llm.py              # Gemini API integration
│   ├── stt.py              # Speech-to-Text processing
│   ├── tts.py              # Text-to-Speech processing
│   ├── whisper.cpp/        # Whisper speech recognition engine
│   └── coqui_utils/        # Coqui TTS models and configuration
│
├── gradio_app/
│   └── app.py              # Gradio interface
│
├── .env                    # Environment variables and API keys
├── requirements.txt        # Python dependencies
└── README.md
```

## Technical Details

- Audio input and output are handled in WAV format.
- Whisper uses the `ggml-large-v3-turbo` model for speech recognition.
- Gemini generates responses in Indonesian.
- Phonetic text processing is used to improve pronunciation accuracy during speech synthesis.
- Coqui TTS uses the `wibowo` speaker from the Indonesian TTS model (v1.2).

## Technologies

Python, FastAPI, Gradio, Whisper.cpp, Google Gemini API, Coqui TTS, Speech Recognition, Natural Language Processing.

## Demonstration

**Project Presentation:**  
https://youtu.be/4jqllXftTcU

**LinkedIn Post:**  
https://www.linkedin.com/posts/muhammad-habil-aswad_naturallanguageprocessing-speechtotext-texttospeech-activity-7329092417524027392-GRrq

## Project Context

Developed as a final project for the Natural Language Processing course, Academic Year 2024/2025, at Universitas Syiah Kuala.
