# AI Based Emotion Recognition System

An AI-powered facial emotion recognition application built with Python, DeepFace, and Streamlit. The system analyzes facial images to identify human emotions and provides personalized Shayari and music recommendations based on the detected emotion.

Users can either capture an image directly through their device camera or upload an existing image to experience emotion-based recommendations through an interactive web interface.

## Project Overview

The Emotion Recognition System combines Artificial Intelligence, Deep Learning, and Computer Vision to recognize human emotions from facial expressions.

Using the DeepFace framework, the application analyzes facial features, identifies the dominant emotion, and generates a personalized experience through emotion-specific Shayari and music suggestions.

The application also includes a feedback mechanism that allows users to submit suggestions and share their experience.

## Key Features

- **AI-Based Emotion Detection:** Identifies dominant human emotions from facial images using DeepFace.
- **Live Camera Capture:** Capture facial images directly through the device camera.
- **Image Upload:** Upload JPG, JPEG, and PNG images for emotion analysis.
- **Face Detection & Highlighting:** Detects faces and highlights the identified facial region.
- **Emotion-Based Shayari:** Displays relevant Shayari according to the detected emotion.
- **Emotion-Based Music Recommendations:** Suggests music based on the user's detected emotional state.
- **Interactive Web Interface:** Provides a simple and responsive interface using Streamlit.
- **Feedback & Suggestions:** Allows users to submit feedback through an integrated email functionality.

## Supported Emotions

The application uses DeepFace's facial emotion analysis capabilities to recognize seven emotion categories:

| Emotion | Description |
|---|---|
| Happy | Identifies positive facial expressions associated with happiness. |
| Sad | Recognizes facial expressions associated with sadness. |
| Angry | Detects expressions associated with anger. |
| Fear | Identifies expressions associated with fear. |
| Surprise | Recognizes expressions associated with surprise. |
| Disgust | Detects expressions associated with disgust. |
| Neutral | Identifies expressions without a strong emotional indication. |

## How It Works

1. Launch the Emotion Recognition application.
2. Choose an image input method: Camera or Upload Image.
3. Capture a photograph or upload an existing facial image.
4. The application processes the image using OpenCV and DeepFace.
5. The detected face is highlighted in the image.
6. DeepFace analyzes facial expressions and identifies the dominant emotion.
7. The detected emotion is displayed on the interface.
8. Users can explore relevant Shayari and music recommendations.
9. Users can share feedback through the suggestion form.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core application development |
| Streamlit | Interactive web application interface |
| DeepFace | Deep learning-based facial emotion analysis |
| OpenCV | Image processing and face detection |
| NumPy | Numerical computations and image array operations |
| Pillow (PIL) | Image loading and manipulation |
| Pygame | Audio-related functionality |
| Python Dotenv | Environment variable management |
| SMTP | Email communication and feedback handling |

## Installation & Setup

Follow these steps to run the application on your local machine.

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

Activate the virtual environment:

**Windows**

```bash
venv\Scripts\activate
```

**Linux / macOS**

```bash
source venv/bin/activate
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

### 5. Configure Environment Variables

Create a `.env` file in the root directory and configure your email credentials.

```env
EMAIL_SENDER=your_email@gmail.com
EMAIL_RECEIVER=receiver_email@gmail.com
EMAIL_PASSWORD=your_app_password
```

Use a Gmail App Password where applicable.

**Important:** Never commit your actual `.env` file, email credentials, or other sensitive information to a public GitHub repository. Add `.env` to `.gitignore`.

### 6. Configure Shayari & Music Resources

Ensure that the emotion-specific Shayari text files and music resources are available in their respective directories.

Verify that the resource paths configured in `Home.py` match the actual file locations.

### 7. Run the Application

```bash
streamlit run Home.py
```

The application will launch in your default web browser. If it does not open automatically, visit the local URL displayed in your terminal.

## Dependencies

The project uses the following Python libraries and packages:

- `streamlit`
- `deepface`
- `numpy`
- `opencv-python-headless`
- `pillow`
- `python-dotenv`
- `pygame`
- `protobuf`

All dependencies are listed in `requirements.txt`.

## Future Enhancements

- **Real-Time Emotion Recognition:** Continuous emotion detection through live camera streaming.
- **Video-Based Emotion Analysis:** Detect emotions from uploaded video files.
- **Personalized Recommendations:** Improve music recommendations based on detected emotions and user preferences.
- **Emotion History:** Maintain a history of previously detected emotions.
- **Data Visualization:** Display emotion analysis through interactive charts and visual reports.
- **Multilingual Shayari:** Introduce Shayari recommendations in multiple languages.
- **Enhanced User Interface:** Improve the overall experience with additional interactive features.

## Repository

GitHub: https://github.com/Rajeev142/Emotion-Recoginition

## License

This project is developed for educational and learning purposes.

## Author

**Rajeev Kumar**

B.Tech – Computer Science and Engineering  
GIFT Autonomous, Bhubaneswar

---

**Bringing Artificial Intelligence and human emotions together through facial recognition, Shayari, and music.**
