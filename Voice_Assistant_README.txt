Voice Assistant

A Dockerized Voice Assistant application that integrates speech
recognition and AI-powered responses to create an interactive
voice-based system.

Features

-   Speech-to-Text processing
-   AI-generated responses
-   Text-to-Speech output
-   Docker support for easy deployment
-   API-based interaction

Tech Stack

-   Python
-   OpenAI API
-   Speech Recognition / PyAudio
-   Docker
-   Flask (Backend)
-   HTML, CSS, JavaScript (Frontend)

Project Structure

Voice-Assistant/ │ ├── server.py # Main Flask backend ├── worker.py #
AI + Speech processing functions ├── requirements.txt # Python
dependencies ├── Dockerfile # Docker configuration ├── templates/ # HTML
frontend files ├── static/ # CSS & JavaScript files └── README.txt #
Project documentation

Installation (Local Setup)

1.  Clone the repository: git clone
    https://github.com/your-username/Voice-Assistant.git cd
    Voice-Assistant

2.  Create virtual environment (optional but recommended): python -m
    venv venv source venv/bin/activate

3.  Install dependencies: pip install -r requirements.txt

4.  Run the application: python server.py

Running with Docker

Build Docker image: docker build -t voice-assistant .

Run container: docker run -p 8000:8000 voice-assistant

Environment Variables

If using external APIs like OpenAI, create a .env file:

OPENAI_API_KEY=your_api_key_here

Future Improvements

-   Add conversation memory
-   Deploy to cloud (AWS / Azure / GCP)
-   Add wake-word detection
-   Improve speech recognition accuracy
-   Add authentication system

Author

Vedant Anantwar

