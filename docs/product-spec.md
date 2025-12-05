# **Product Specification: SermonSync**

## **1\. Executive Summary**

**SermonSync** is a cloud-based Python application designed to process Korean sermons from YouTube. It automatically generates English subtitles (burned into the video) and comprehensive English study notes. The application is hosted on **Google Colab** to leverage free GPU resources and utilizes **Gradio** to provide a mobile-accessible frontend.

## **2\. User Stories**

* **As a user**, I want to paste a YouTube link of a Korean sermon so that I don't have to manually download or convert files.  
* **As a user**, I want the system to automatically translate the audio directly to English so that I can understand the content without knowing Korean.  
* **As a user**, I want a downloadable video file with hardcoded English subtitles so that I can watch it offline on my phone or TV.  
* **As a user**, I want a structured PDF or Markdown summary of the sermon so that I can review the theology and scripture references quickly.  
* **As a user**, I want to access this tool from my mobile phone while the heavy processing happens in the cloud.

## **3\. Functional Requirements**

### **3.1 Input**

* **Interface:** Web-based input field (Gradio).  
* **Data:** Standard YouTube URL.  
* **Validation:** System must verify the URL is valid and reachable before processing.

### **3.2 Core Processing**

1. **Download:** Fetch highest quality video (up to 1080p) and separate audio track.  
2. **Transcription/Translation:** Use AI (Whisper) to listen to Korean audio and output English text with timestamps.  
3. **Notes Generation:** Use LLM (GPT-4o) to analyze the transcript and generate structured notes.  
4. **Subtitle Rendering:** Burn English subtitles into the video frames permanently.

### **3.3 Output**

* **Video File:** .mp4 format with hardcoded English subtitles.  
* **Notes File:** .md (Markdown) containing summary, scriptures, and key points.  
* **Storage:** All outputs must be automatically saved to the user's Google Drive to prevent data loss upon runtime disconnect.

## **4\. Non-Functional Requirements**

* **Performance:** Processing should not exceed 2x the video length (e.g., 1-hour video should process in \< 2 hours).  
* **Accessibility:** The UI must be responsive and usable on mobile devices via the Gradio public link.  
* **Cost Efficiency:** Must utilize Google Colab Free Tier (Tesla T4 GPU).  
* **Persistence:** No data should be stored solely on the ephemeral Colab VM.