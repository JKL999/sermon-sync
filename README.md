# SermonSync

A cloud-based application that automatically processes Korean sermons from YouTube, translates them to English, generates subtitles, and creates comprehensive study notes.

## Features

- **Video Download**: Downloads Korean sermons from YouTube (up to 1080p)
- **Speech-to-Text Translation**: Automatically translates Korean audio to English using OpenAI Whisper (large-v3)
- **Subtitle Burning**: Hardcodes English subtitles directly into the video for offline viewing
- **Study Notes Generation**: Uses GPT-4o to generate comprehensive theological study guides including:
  - Executive summaries
  - Scripture references
  - Key theological points
  - Daily life applications
  - Cultural context

## Quick Start

### 1. Open in Google Colab

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/jkl999/sermon-sync/blob/main/SermonSync.ipynb)

### 2. Set Up OpenAI API Key

1. Click the **🔑 Secrets** icon in the left sidebar of Colab
2. Add a new secret named `OPENAI_API_KEY`
3. Paste your OpenAI API key as the value
4. Toggle the switch to enable notebook access

### 3. Run the Notebook

1. Run **Cell 1** to install dependencies and mount Google Drive
2. Run **Cell 2** to load core functions
3. Run **Cell 3** to launch the Gradio interface
4. A public URL will be generated (e.g., `https://xxxxx.gradio.live`)
5. Open this URL on any device to access SermonSync

## Usage

1. Paste a YouTube URL containing a Korean sermon
2. Click **Process**
3. Wait for processing (typically 1-2x the video duration)
4. View the subtitled video and study notes
5. Download outputs from Google Drive at `/SermonSync/final_outputs/`

## Output Files

All outputs are saved to your Google Drive under `/MyDrive/SermonSync/`:

```
SermonSync/
├── raw_downloads/     # Temporary downloaded videos
├── transcripts/       # .srt subtitle files and .json transcripts
└── final_outputs/     # Final subtitled videos and .md study notes
```

## Tech Stack

| Component | Technology |
|-----------|-----------|
| Hosting | Google Colab (Free Tier with Tesla T4 GPU) |
| Frontend | Gradio v4.x+ |
| Video Download | yt-dlp |
| Speech-to-Text | OpenAI Whisper (large-v3 model) |
| LLM/Notes | OpenAI GPT-4o |
| Video Processing | FFmpeg |
| Storage | Google Drive |

## Requirements

- Google account (for Colab and Drive)
- OpenAI API key (for GPT-4o note generation)
- Stable internet connection

## License

MIT License
