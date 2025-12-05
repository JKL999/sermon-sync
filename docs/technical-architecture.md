# **Technical Architecture: SermonSync**

## **1\. System Context Diagram**

graph TD  
    User((User Mobile/Laptop))  
    Colab\[Google Colab Runtime\]  
    Drive\[(Google Drive)\]  
    YouTube\[YouTube Servers\]  
    OpenAI\[OpenAI API\]

    User \-- "1. Paste Link (via Gradio)" \--\> Colab  
    Colab \-- "2. Download Video" \--\> YouTube  
    Colab \-- "3. Save Raw & Final Files" \--\> Drive  
    Colab \-- "4. Generate Notes" \--\> OpenAI  
    Colab \-- "5. Serve UI via Tunnel" \--\> User

## **2\. Infrastructure: "The Cloud Notebook"**

We are bypassing traditional server hosting (AWS/Heroku) in favor of **Google Colab** to solve the GPU cost and timeout issues.

* **Compute:** Google Colab Free Tier.  
  * **Hardware:** NVIDIA Tesla T4 GPU (Required for fast Whisper transcription).  
  * **Runtime:** Python 3.10+.  
* **Storage:** Google Drive.  
  * Mounted at /content/drive/MyDrive/.  
  * Used for persistent storage of inputs (temp audio) and outputs (final video).  
* **Networking:** Gradio Tunneling.  
  * app.launch(share=True) creates a reverse proxy, allowing the local Colab server to be accessed via a public https://\*.gradio.live URL.

## **3\. Technology Stack**

| Component | Tool | Version/Note |
| :---- | :---- | :---- |
| **Frontend** | **Gradio** | v4.x+. Provides the web UI and tunneling. |
| **Video Downloader** | **yt-dlp** | The industry standard. Must support m4a and mp4. |
| **ASR (Speech-to-Text)** | **OpenAI Whisper** | Model: large-v3. Task: translate. |
| **LLM (Intelligence)** | **OpenAI GPT-4o** | Via openai Python SDK. |
| **Video Processing** | **FFmpeg** | Accessed via CLI or ffmpeg-python wrapper. |
| **Authentication** | **Colab Secrets** | Use google.colab.userdata for API keys. |

## **4\. Directory Structure (Google Drive)**

To ensure neatness and persistence, the app will create the following structure in the user's Drive:

/MyDrive  
    /SermonSync  
        /raw\_downloads      \<-- Temporary raw mp4/mp3 files  
        /transcripts        \<-- .srt and .json files  
        /final\_outputs      \<-- Final subtitled videos and .md notes

## **5\. Critical Constraints**

* **Runtime Timeouts:** Colab runtimes can disconnect if the browser tab is closed.  
  * *Mitigation:* The user must keep the Colab tab open on their "host" machine (laptop) while accessing the UI from their phone.  
* **GPU Memory:** The large-v3 model requires \~10GB VRAM.  
  * *Mitigation:* The Tesla T4 has 16GB VRAM, which is sufficient. We must ensure we don't load multiple models simultaneously.