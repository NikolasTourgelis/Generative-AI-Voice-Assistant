# Generative AI Voice Assistant

## Project Overview

An interactive Generative AI-powered voice assistant developed in Python and Jupyter Notebook. The application integrates Large Language Models (LLMs), Natural Language Processing (NLP), speech recognition, and text-to-speech technologies to enable human-AI interaction through both text and voice.

## Key Features

- AI-powered conversational responses using the OpenAI API.
- Speech-to-text transcription using OpenAI Whisper.
- Text-to-speech synthesis using Google Text-to-Speech (gTTS).
- Conversational context retention.
- Animated avatar with mouth movement during speech.
- Interactive user interface using ipywidgets.
- Greek-language conversation support.
- Secure API key input.

## Technologies Used

- Python
- OpenAI API
- Whisper
- Natural Language Processing (NLP)
- Generative AI
- Google Text-to-Speech
- Jupyter Notebook
- ipywidgets
- SoundDevice
- SciPy

## System Architecture

```mermaid
flowchart TD
    A[User Input] --> B[Text Input]
    A --> C[Voice Input]
    C --> D[Whisper Speech-to-Text]
    B --> E[OpenAI LLM]
    D --> E
    F[Conversation History] <--> E
    E --> G[AI Response]
    G --> H[Text-to-Speech]
    H --> I[Audio Output]
    H --> J[Animated Avatar]
```

## User Interface

The application provides an interactive interface that allows users to communicate with the AI assistant through written messages or microphone recordings.

## Installation

Clone the repository:

```bash
git clone https://github.com/NikolasTourgelis/Generative-AI-Voice-Assistant.git
```

Navigate to the project directory:

```bash
cd Generative-AI-Voice-Assistant
```

Install the required dependencies:

```bash
pip install -r requirements.txt
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open `AI_Voice_Assistant.ipynb`, execute the cells, and enter your OpenAI API key when prompted.

## Potential Applications

- AI-powered customer support
- Virtual assistants
- Interactive educational systems
- Voice-enabled applications
- Conversational AI interfaces
- Human-computer interaction

## Future Improvements

- Real-time speech recognition
- Advanced lip synchronization
- Multilingual support
- Web-based deployment
- Retrieval-Augmented Generation (RAG)
- Integration with external knowledge bases

## Author

Nikolas Tourgelis

## License

This project is licensed under the MIT License.
