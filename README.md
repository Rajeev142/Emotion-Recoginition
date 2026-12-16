# Emotion Recognition System

An AI-powered Emotion Recognition application that detects human emotions from facial images using DeepFace. Users can capture an image through their camera or upload an existing image to identify their facial emotion and receive emotion-based Shayari and music suggestions.

## Project Overview

The Emotion Recognition System is a Python-based application designed to identify human facial emotions using deep learning and computer vision.

The application analyzes a facial image and detects the dominant emotion. Based on the detected emotion, it provides suitable Shayari and music recommendations to create a more interactive user experience.

Users can also submit suggestions through the application.

## Features

- **Facial Emotion Detection:** Detects the dominant emotion from facial images.
- **Camera Input:** Capture an image directly using the device camera.
- **Image Upload:** Upload JPG, JPEG, or PNG images for emotion analysis.
- **Face Detection:** Identifies and highlights the detected face in the image.
- **Emotion-Based Shayari:** Displays Shayari according to the detected emotion.
- **Emotion-Based Music:** Provides music suggestions based on the detected emotion.
- **Interactive Interface:** Simple and user-friendly interface built with Streamlit.
- **Suggestion Form:** Allows users to submit feedback and suggestions through email.

## Supported Emotions

The application uses DeepFace for facial emotion analysis.

Supported emotion categories include:

- Happy
- Sad
- Angry
- Fear
- Surprise
- Disgust
- Neutral

## How It Works

1. Open the Emotion Recognition application.
2. Select an input method: Use Camera or Upload Image.
3. Capture or upload a facial image.
4. The application analyzes the image using DeepFace.
5. The detected face is highlighted in the image.
6. The application displays the dominant emotion.
7. Users can view emotion-based Shayari or play suggested music.
8. Users can submit feedback through the suggestion form.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Streamlit | Web application interface |
| DeepFace | Facial emotion analysis |
| OpenCV | Image processing and face highlighting |
| NumPy | Numerical and image array operations |
| Pillow (PIL) | Image loading and processing |
| Pygame | Audio-related dependency |
| Python Dotenv | Environment variable management |
| SMTP | Email communication |

## Project Structure

```text
Emotion-Recoginition/
│
├── Home.py
├── requirements.txt
├── README.md
├── .env
│
├── shayri/
│   ├── happy/
│   ├── sad/
│   ├── angry/
│   ├── fear/
│   ├── surprise/
│   ├── disgust/
│   └── neutral/
│
└── music/
    ├── Happy/
    ├── Sad/
    ├── Angry/
    ├── Fear/
    ├── Surprise/
    ├── Disgust/
    └── Neutral/
```

*The Shayari and music folders contain the emotion-based text and audio files used by the application. Their paths should be configured correctly in the application.*

## Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/Rajeev142/Emotion-Recoginition.git
```

### 2. Navigate to the Project Directory

```bash
cd Emotion-Recoginition
```

### 3. Create a Virtual Environment

```bash
python -m venv venv
```

Activate the environment:

**Windows:**
```bash
venv\Scripts\activate
```

**Linux / macOS:**
```bash
source venv/bin/activate
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

### 5. Configure Environment Variables

Create a `.env` file in the project root directory.

```env
EMAIL_SENDER=your_email@gmail.com
EMAIL_RECEIVER=receiver_email@gmail.com
EMAIL_PASSWORD=your_app_password
```

Use a Gmail App Password where applicable. Never upload your actual email credentials or `.env` file to GitHub.

### 6. Configure Shayari and Music Files

Add the required Shayari text files and music files into their respective emotion folders.

Make sure the folder paths in `Home.py` point to the correct locations on your system.

### 7. Run the Application

```bash
streamlit run Home.py
```

The application will open in your default web browser.

## Requirements

The project dependencies are listed in `requirements.txt`.

- streamlit
- deepface
- numpy
- opencv-python-headless
- pillow
- python-dotenv
- pygame
- protobuf

## Future Enhancements

- Real-time emotion detection through continuous camera input.
- Emotion detection from video streams.
- Emotion-based personalized music recommendations.
- Improved emotion analysis and visualization.
- Emotion detection history.
- Additional language support for Shayari.
- Improved user experience and interface design.

## Repository

GitHub: https://github.com/Rajeev142/Emotion-Recoginition

## License

This project is developed for educational and learning purposes.
