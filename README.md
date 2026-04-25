# Reel Simulator

Reel Simulator is a web application designed to generate and simulate short-form video content, such as Instagram Reels, YouTube Shorts, or TikToks. It provides an automated pipeline for downloading video content, applying custom overlays, extracting and cropping preview frames, and generating final high-quality videos formatted for mobile platforms.

## Key Features

* **Video Downloading and Processing**: Downloads video from URLs and supports extraction of specific time clips.
* **Smart Text Overlay**: Integrates with the Groq API to format and apply intelligent dynamic text overlays to your videos.
* **Custom Backgrounds and Gradients**: Supports uploading custom image backgrounds or applying solid/gradient colors to fit specific visual styles.
* **Template Generation**: Prepares standard 9:16 vertical video templates designed precisely for social media platforms.
* **Cropping and Preview Extraction**: Extracts preview frames before processing, allowing users to accurately configure X, Y, width, and height cropping percentages.
* **FastAPI Backend**: Powered by Python and FastAPI for fast, asynchronous endpoint processing.

## Tech Stack

* **Backend**: FastAPI, Uvicorn, Python 3.11
* **Video Processing**: FFmpeg
* **AI Integration**: Groq API
* **Deployment**: Configured for deployment on Render

## Setup and Installation

1. Install Python dependencies:
   pip install -r requirements.txt

2. Set up environment variables:
   Create a .env file and add your Groq API key:
   GROQ_API_KEY=your_api_key_here

3. Run the application:
   uvicorn app:app --host 0.0.0.0 --port 8000

The web interface will be available at http://localhost:8000.
