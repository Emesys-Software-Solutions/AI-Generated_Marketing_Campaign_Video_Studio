# 🎬 AI Marketing Campaign Video Studio

> **Transforming Product Briefs into Marketing Videos with Generative AI**
>
> An AI-assisted marketing video creation platform that converts structured product briefs into editable scripts and scene-by-scene storyboards, then produces narrated, subtitled MP4 videos using Google Gemini, Google Cloud Text-to-Speech, and FFmpeg.

---

<p align="center">

![Status](https://img.shields.io/badge/Status-Working%20Prototype-success?style=for-the-badge)
![AI Powered](https://img.shields.io/badge/AI-Powered-blue?style=for-the-badge)
![Generative AI](https://img.shields.io/badge/Generative-AI-purple?style=for-the-badge)
![Video Studio](https://img.shields.io/badge/Domain-Marketing%20Video-orange?style=for-the-badge)
![License](https://img.shields.io/badge/License-Proprietary-darkred?style=for-the-badge)

</p>

---

# 📑 Table of Contents

- [Project Overview](#-project-overview)
- [Problem Statement](#-problem-statement)
- [Our Solution](#-our-solution)
- [Key Features](#-key-features)
- [System Workflow](#-system-workflow)
- [Technology Stack](#-technology-stack)
- [Project Architecture](#-project-architecture)
- [Project Demo](#-project-demo)
- [Project Screenshots](#-project-screenshots)
- [Testing and Results](#-testing-and-results)
- [Current Scope and Limitations](#-current-scope-and-limitations)
- [Future Enhancements](#-future-enhancements)
- [License](#-license)

---

# 🎬 Project Overview

The **AI Marketing Campaign Video Studio** is a web-based application designed to simplify the creation of short marketing videos. It takes a structured product or campaign brief and guides the user through script generation, storyboard creation, scene review, voiceover generation, subtitle preparation, and final video export.

The platform combines **Generative AI, text-to-speech technology, and automated video processing** in a single workflow. Users can create campaigns with a target duration of **15, 30, or 60 seconds** and select an output aspect ratio of **9:16, 16:9, or 1:1**.

Google Gemini assists with marketing copy and scene planning, while users retain control over the storyboard and provide the visual assets used in each scene.

---

# 🚩 Problem Statement

Creating a short marketing video often requires several separate activities and tools, including copywriting, storyboarding, sourcing visuals, recording narration, preparing subtitles, and editing the final video.

For small businesses and marketing teams, coordinating these activities can increase production time, cost, and complexity.

### Major Challenges

- ✍️ Writing concise and engaging marketing scripts
- 🧩 Converting a product brief into a structured storyboard
- 🎞️ Planning scenes to fit a target video duration
- 🎨 Collecting and managing suitable visual assets
- 🎙️ Recording and synchronising narration
- 💬 Preparing subtitles with appropriate timing
- ⏱️ Maintaining scene duration and sequence consistency
- 🎬 Combining visuals, narration, subtitles, and music into a final video
- 🔁 Managing revisions across multiple production stages

---

# 💡 Our Solution

The platform provides a guided, AI-assisted workflow that takes users from a product brief to a downloadable marketing video.

### Core Solution

- AI-assisted marketing script generation using Google Gemini
- Automatic scene-by-scene storyboard creation
- Scene-level editing, reordering, retiming, regeneration, and approval
- Upload support for images and video clips as scene visuals
- Per-scene narration using Google Cloud Text-to-Speech
- Subtitle generation in SRT and WebVTT formats
- Optional background music
- Automated MP4 assembly and validation using FFmpeg
- Campaign management and provider-status visibility

---

# 🚀 Key Features

## 📝 Campaign Creation

- Create and manage marketing campaigns
- Enter a structured product or campaign brief
- Add an optional product image
- Select a target duration: 15, 30, or 60 seconds
- Select an output format: 9:16, 16:9, or 1:1
- View, edit, and delete saved campaigns

## 🤖 AI Script and Storyboard Generation

- Generate marketing scripts using Google Gemini
- Create scene-by-scene storyboards
- Organise generated content into a predefined scene structure
- Validate AI responses before saving
- Regenerate individual scenes when revisions are required

## 🎞️ Scene Studio

- Review each storyboard scene
- Edit scene content
- Reorder scenes
- Adjust scene duration
- Regenerate scene content
- Delete scenes when required
- Approve and lock the storyboard before export
- Reopen the storyboard for further changes

## 🖼️ Visual Asset Management

- Upload still images for individual scenes
- Upload video clips for individual scenes
- Associate visual assets with storyboard scenes
- Track whether scene content is generated, edited, or uploaded

**Note:** AI image and video generation are defined as provider extension points, but a live image- or video-generation model is not currently connected. Scene visuals are supplied by the user through uploads.

## 🎙️ AI Voiceover

- Generate narration for individual scenes
- Use Google Cloud Text-to-Speech
- Configure language and voice
- Adjust speaking rate and pitch
- Configure supported voice settings
- Generate audio for the approved scene content

## 💬 Subtitle Generation

- Generate subtitle cues from the script and synthesised narration
- Prepare SRT subtitle files
- Prepare WebVTT subtitle files
- Time subtitle cues against the narration audio

## 🎬 Video Export

- Assemble approved scenes into an MP4 video
- Combine uploaded images and video clips
- Add generated voiceover
- Include optional background music
- Apply scene transitions
- Produce H.264 video and AAC audio
- Validate the exported video
- Download the final MP4

## 📁 Campaign Management

- Save and revisit campaigns
- View campaign details and production progress
- Manage storyboard and scene assets
- Track provider availability and job status

---

# 🔄 System Workflow

```text
User
  │
  ▼
Create Campaign
  │
  ▼
Enter Product / Campaign Brief
  │
  ▼
Google Gemini
  │
  ├── Generate Marketing Script
  └── Generate Scene-by-Scene Storyboard
  │
  ▼
Scene Studio
  │
  ├── Edit Scenes
  ├── Reorder Scenes
  ├── Adjust Duration
  ├── Regenerate Scenes
  └── Approve Storyboard
  │
  ▼
Upload Scene Visuals
  │
  ├── Images
  └── Video Clips
  │
  ▼
Google Cloud Text-to-Speech
  │
  ▼
Generate Voiceover and Subtitle Timing
  │
  ▼
FFmpeg Video Assembly
  │
  ├── Visual Assets
  ├── Voiceover
  ├── Optional Background Music
  └── Scene Transitions
  │
  ▼
MP4 Validation
  │
  ▼
Download Final Marketing Video
```

---

# 🛠 Technology Stack

### Frontend

- React 19
- TypeScript
- React Router
- Vite
- Tailwind CSS

### Backend

- Python 3.11+
- FastAPI
- Uvicorn
- Pydantic v2

### AI and Generative Services

- Google Gemini
- Google GenAI SDK

### Text-to-Speech

- Google Cloud Text-to-Speech

### Video and Audio Processing

- FFmpeg
- ffprobe
- H.264 video encoding
- AAC audio encoding

### Database and Persistence

- SQLAlchemy 2
- Alembic
- SQLite (default)
- PostgreSQL (configurable)

### API and Data Validation

- REST APIs
- Pydantic schema validation
- OpenAPI documentation

### Testing and Code Quality

- pytest
- Vitest
- Ruff
- TypeScript compiler

### Development Tools

- Git
- GitHub
- Visual Studio Code

---

# 🏗 Project Architecture

```text
                 User / Marketing Team
                          │
                          ▼
                 React Web Application
                 (TypeScript + Vite)
                          │
                          ▼
                    FastAPI Backend
                          │
          ┌───────────────┼────────────────┐
          │               │                │
          ▼               ▼                ▼
    Campaign &        AI Script /      Voiceover &
    Scene Services    Storyboard       Subtitle Services
          │           (Gemini)          (Google Cloud TTS)
          │               │                │
          └───────────────┼────────────────┘
                          │
                          ▼
                   Database Layer
                 (SQLAlchemy / SQLite /
                    PostgreSQL)
                          │
                          ▼
                  Media Asset Storage
                          │
                          ▼
                    FFmpeg Engine
                          │
                          ▼
                 MP4 Export & Validation
                          │
                          ▼
                  Downloadable Video
```

---

# 🎥 Project Demo

<p align="center">

<!-- Add the project demo URL and thumbnail when available. -->

**Project demo link and thumbnail can be added here.**

</p>

---

# 📷 Project Screenshots

The technical project report contains screenshots of the running application. Add the corresponding image files to an `images/` directory in the repository and update the paths below.

## 📝 Campaign Creation

<p align="center">
  <img src="images/campaign-creation.png" alt="Campaign Creation" width="900">
</p>

---

## 🤖 Generated Script and Storyboard

<p align="center">
  <img src="images/script-storyboard.png" alt="Generated Script and Storyboard" width="900">
</p>

---

## 🎞️ Scene Studio

<p align="center">
  <img src="images/scene-studio.png" alt="Scene Studio" width="900">
</p>

---

## 🎙️ Voiceover Configuration

<p align="center">
  <img src="images/voiceover-configuration.png" alt="Voiceover Configuration" width="900">
</p>

---

## 🎬 Video Export

<p align="center">
  <img src="images/video-export.png" alt="Video Export" width="900">
</p>

---
## 🎥 Project Demo
<p align="center">
  <a href="https://vimeo.com/1256704116">
    <img
      src="images/AI_Marketing_Video_Studio_Demo.jpeg"
      alt="Watch AI_Marketing_Video_Studio Demo"
      width="900"
    />
  </a>
</p>

<p align="center">
  ▶️ <b>Click the thumbnail to watch the full project demo on Vimeo</b>
</p>

---

# 📊 Testing and Results

The project report records the following automated test results from a previously completed clean-environment verification run:

- **599 backend tests** passed using pytest
- **56 frontend tests** passed using Vitest

The report notes that these tests were not rerun for the current report revision. External AI service calls were mocked during automated testing.

### Verification Coverage

- Campaign and API operations
- Request and response validation
- Script and storyboard workflows
- Scene editing and approval
- Voiceover and subtitle workflows
- Video export and validation
- Frontend application behaviour

---

# ⚙️ Current Scope and Limitations

- The application currently supports a single-user workflow; user accounts and authentication are not included.
- Scene images and video clips are uploaded by the user.
- AI image and AI video generation are not connected to live generation models; provider interfaces are available as extension points.
- Cloud object storage and background worker queues are not currently included.
- Burned-in captions and on-screen text overlays are outside the current implementation scope.
- The application is designed to run locally, with SQLite as the default database and PostgreSQL available as a configurable option.

---

# 🔮 Future Enhancements

- Integrate live AI image-generation providers
- Integrate AI video-generation providers
- Add user accounts, authentication, and role-based access
- Introduce cloud-based media storage
- Add background processing and job queues
- Support burned-in captions and on-screen text overlays
- Expand campaign collaboration and review capabilities
- Add more export presets and media customisation options

---

# 📄 License

<!-- Add the applicable license and usage terms before public distribution. -->

This project is proprietary. Usage, modification, and distribution are subject to the project owner's permission.

---

<p align="center">

**Made with ❤️ to simplify marketing video production through Generative AI.**

</p>
