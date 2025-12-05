# **Implementation Guide & Reference Code**

This guide provides the specific implementation details for the Junior Engineer to build **SermonSync**.

## **Phase 1: Environment Setup (The Colab Cell)**

This code block must be run at the start of every session to prepare the ephemeral environment.

\# \--- INSTALLATION CELL \---  
\# Run this first\!  
\!apt-get install ffmpeg \-y  
\!pip install yt-dlp openai-whisper ffmpeg-python openai gradio

\# \--- MOUNT DRIVE \---  
from google.colab import drive  
import os

drive.mount('/content/drive')

\# Define Paths  
BASE\_DIR \= "/content/drive/MyDrive/SermonSync"  
DIRS \= {  
    "raw": f"{BASE\_DIR}/raw\_downloads",  
    "final": f"{BASE\_DIR}/final\_outputs",  
    "transcripts": f"{BASE\_DIR}/transcripts"  
}

for d in DIRS.values():  
    os.makedirs(d, exist\_ok=True)

print("✅ System Ready & Drive Mounted")

## **Phase 2: Core Modules**

### **A. Video Downloader (yt-dlp)**

**Goal:** Download video and audio separately to ensure high quality, then merge path references.

import yt\_dlp

def download\_sermon(url):  
    ydl\_opts \= {  
        'format': 'bestvideo\[ext=mp4\]+bestaudio\[ext=m4a\]/best\[ext=mp4\]/best',  
        'outtmpl': f'{DIRS\["raw"\]}/%(title)s.%(ext)s',  
        'restrictfilenames': True,  
    }  
    with yt\_dlp.YoutubeDL(ydl\_opts) as ydl:  
        info \= ydl.extract\_info(url, download=True)  
        video\_path \= ydl.prepare\_filename(info)  
        \# yt-dlp automatically merges video+audio if ffmpeg is present  
        \# but we need to extract audio specifically for Whisper if it's not a clear file  
          
    return video\_path, info\['title'\]

### **B. Transcription Engine (Whisper)**

Goal: Translate Korean Audio $\\rightarrow$ English Text with timestamps.  
Critical: Use task="translate".  
import whisper  
import torch

def transcribe\_video(video\_path):  
    \# Check for GPU  
    device \= "cuda" if torch.cuda.is\_available() else "cpu"  
    print(f"Loading Whisper on {device}...")  
      
    model \= whisper.load\_model("large-v3", device=device)  
      
    \# Transcribe with translation enabled  
    result \= model.transcribe(  
        video\_path,  
        task="translate", \# DIRECT KOREAN \-\> ENGLISH  
        verbose=False  
    )  
      
    return result \# Returns dict with 'segments' and 'text'

### **C. Subtitle Generation (.srt)**

**Goal:** Convert Whisper segments to SRT format for FFmpeg.

def format\_time(seconds):  
    hours \= int(seconds // 3600\)  
    minutes \= int((seconds % 3600\) // 60\)  
    seconds \= seconds % 60  
    return f"{hours:02}:{minutes:02}:{seconds:06.3f}".replace('.', ',')

def generate\_srt(segments, output\_path):  
    with open(output\_path, 'w', encoding='utf-8') as f:  
        for i, segment in enumerate(segments):  
            start \= format\_time(segment\['start'\])  
            end \= format\_time(segment\['end'\])  
            text \= segment\['text'\].strip()  
              
            f.write(f"{i+1}\\n")  
            f.write(f"{start} \--\> {end}\\n")  
            f.write(f"{text}\\n\\n")  
              
    return output\_path

### **D. Note Generation (GPT-4o)**

**Goal:** Create the study guide.

from openai import OpenAI  
from google.colab import userdata

def generate\_notes(full\_transcript\_text):  
    client \= OpenAI(api\_key=userdata.get('OPENAI\_API\_KEY'))  
      
    prompt \= f"""  
    Analyze the following sermon transcript. Provide a comprehensive study guide in Markdown format.  
    Include:  
    1\. Executive Summary  
    2\. Key Scripture References  
    3\. Main Theological Points (Bulleted)  
    4\. Application for Daily Life  
    5\. Cultural Context (if applicable)  
      
    Transcript:  
    {full\_transcript\_text\[:15000\]} ... (truncate if too long)  
    """  
      
    response \= client.chat.completions.create(  
        model="gpt-4o",  
        messages=\[{"role": "user", "content": prompt}\]  
    )  
      
    return response.choices\[0\].message.content

### **E. Video Burning (FFmpeg)**

**Goal:** Hardcode the subtitles.

import ffmpeg

def burn\_subtitles(video\_path, srt\_path, output\_path):  
    input\_video \= ffmpeg.input(video\_path)  
      
    \# "force\_style" is used to style the subtitles (Yellow text, black outline)  
    style \= "FontName=Arial,FontSize=24,PrimaryColour=\&H00FFFF,Outline=1,Shadow=1"  
      
    (  
        ffmpeg  
        .output(input\_video, output\_path, vf=f"subtitles='{srt\_path}':force\_style='{style}'", acodec='copy')  
        .overwrite\_output()  
        .run()  
    )  
    return output\_path

## **Phase 3: The UI (Gradio)**

Combine all functions into the app.py logic.

import gradio as gr

def process\_pipeline(url):  
    \# 1\. Download  
    video\_path, title \= download\_sermon(url)  
      
    \# 2\. Transcribe  
    transcript\_result \= transcribe\_video(video\_path)  
      
    \# 3\. Save SRT  
    srt\_path \= f"{DIRS\['transcripts'\]}/{title}.srt"  
    generate\_srt(transcript\_result\['segments'\], srt\_path)  
      
    \# 4\. Burn Subtitles  
    final\_video\_path \= f"{DIRS\['final'\]}/{title}\_subtitled.mp4"  
    burn\_subtitles(video\_path, srt\_path, final\_video\_path)  
      
    \# 5\. Generate Notes  
    notes \= generate\_notes(transcript\_result\['text'\])  
    notes\_path \= f"{DIRS\['final'\]}/{title}\_notes.md"  
    with open(notes\_path, 'w') as f:  
        f.write(notes)  
          
    return final\_video\_path, notes

\# UI Definition  
with gr.Blocks() as app:  
    gr.Markdown("\# ⛪ SermonSync")  
      
    with gr.Row():  
        url\_in \= gr.Textbox(label="YouTube URL")  
        btn \= gr.Button("Process", variant="primary")  
          
    with gr.Row():  
        vid\_out \= gr.Video(label="Final Video")  
        notes\_out \= gr.Markdown(label="Sermon Notes")  
          
    btn.click(process\_pipeline, inputs=url\_in, outputs=\[vid\_out, notes\_out\])

\# Launch with Sharing enabled  
app.launch(share=True, debug=True)  
