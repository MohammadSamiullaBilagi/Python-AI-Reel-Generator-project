# Python AI Reel Generator

An AI-powered Reel/Shorts generator built with Python.  
This project takes in JPG images, generates realistic AI voice narration using the ElevenLabs Text-to-Speech API, and then converts the images into a video reel with synced audio.

Ideal for creators, educators, and marketers who want to create professional short-form videos automatically.

## ✨ Features
- Accepts multiple JPG images as input  
- Generates natural AI narration using ElevenLabs API  
- Creates a slideshow-style video from images  
- Adds the generated audio voiceover to the video  
- Exports final video in `.mp4` format (ready for Instagram Reels, YouTube Shorts, TikToks)  

## 🛠 Tech Stack
- Python 3.9+  
- ElevenLabs API – Text-to-Speech (TTS)  
- MoviePy – Video creation and editing  
- FFmpeg – Optional for optimized rendering  
- OpenCV / Pillow – Image handling  

## 🔄 Workflow
1. User provides a folder of `.jpg` images.  
2. Script sends input text to ElevenLabs → retrieves AI-generated audio file.  
3. Images are stitched into a video sequence.  
4. AI voiceover is added as background audio.  
5. Final video is exported in `.mp4` format.  

## 🎯 Example Use Cases
- Auto-generate educational reels from lecture slides.  
- Create quick promotional videos with narration.  
- Convert blog content into short video reels.  
- Generate storytelling videos with AI voiceover.  

## 🚀 Future Improvements
- Add support for background music  
- Support for `.png` / `.jpeg` formats  
- Auto-caption generation  
- Support for multiple voice styles  

## 📜 License
This project is licensed under the MIT License – free to use and modify.
