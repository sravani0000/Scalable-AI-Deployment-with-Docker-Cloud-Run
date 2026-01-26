Real-Time Speech Processing and Sentiment Analysis
A scalable Flask-based web application that transcribes voice input and performs sentiment analysis using Google Cloud Vertex AI's multimodal LLM capabilities.




🚀 Overview
This project provides a voice-only interface where users can record or upload audio to receive instant transcription and sentiment feedback. The system uses a single multimodal LLM API call to process both transcription and sentiment, making the workflow highly efficient.





🛠️ Architecture
The application is built using the Strategy Design Pattern and Singleton Metaclass to ensure maintainable and scalable code.



Frontend: HTML5, Tailwind CSS, and JavaScript (MediaRecorder API).




Backend: Python/Flask containerized with Docker.




Cloud Services: * Google Cloud Run: Serverless deployment and scaling.



Vertex AI (Multimodal LLM): Combined transcription and sentiment analysis.



Text-to-Speech (TTS) API: Audio response generation.



Cloud Storage: Secure file management.


📦 Project Structure

app.py: Main application routes and logic integration.




services.py: Core logic for interacting with Google Cloud APIs using Design Patterns.



Dockerfile: Configuration for containerizing the Flask app.



uploads/: Temporary storage for user-uploaded audio and JSON analysis results.





static/audios/: Directory for generated text-to-speech responses.



🔧 Prerequisites
Docker installed.

Google Cloud Project with Vertex AI and TTS APIs enabled.

Service Account credentials (.json file).
