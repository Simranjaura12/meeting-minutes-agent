# Meeting Minutes Generator

Automatically generates meeting minutes from audio transcripts using OpenAI Whisper and LLaMA-3.

## Features

- Transcribe audio recordings of meetings using OpenAI Whisper.
- Summarize transcripts into meeting minutes.
- Extract key discussion points, takeaways, and action items with owners.
- Output in clean markdown format.


## Requirements

- Python 3.10+
- PyTorch
- Transformers
- HuggingFace Hub account
- Google Colab 

Install dependencies:

```bash
pip install -r requirements.txt

Usage:
In Colab Notebook
Open notebooks/MeetingMinutes.ipynb.
Mount your Google Drive.
Provide HuggingFace and OpenAI tokens.
Upload or select an audio file(the audio can be downloaded from here- https://huggingface.co/datasets/huuuyeah/MeetingBank_Audio/tree/main).
Run all cells to generate meeting minutes.

