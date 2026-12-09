# Anubhav — Image-to-Speech & Assistive Learning Web App

An assistive Django web application built to support visually impaired users, travelers, and students by converting captured images into spoken audio, translated speech, and evaluated arithmetic answers.

## Features

- **Visual Assistance Mode (`/visual` → `main`):** Captures an image, extracts text using **EasyOCR**, and converts it into spoken audio via **gTTS** (`music.mp3` playback via `playsound`).
- **Traveler Translation Mode (`/traveller` → `travel`):** Captures text from an image with **EasyOCR**, translates it into the target language (e.g., Marathi via `translate`), and reads the translated output aloud using **gTTS**.
- **Student Arithmetic Mode (`/helpstudent` → `student`):** Extracts mathematical expressions from captured images via **EasyOCR**, evaluates the expression, and speaks the computed result (`<expr>=<result>`) using **gTTS**.
- **Webcam Capture UI:** Browser-based webcam capture (`mini/js/webcam.js`) integrated with Django templates (`mini/templates/mini/`).

## Tech Stack

- **Backend:** Python, Django (`django_miniproject`, `mini`)
- **OCR & Vision:** EasyOCR, OpenCV (`cv2`), Matplotlib
- **Speech & Translation:** gTTS (Google Text-to-Speech), `playsound`, `translate`
- **Frontend:** HTML, CSS, JavaScript (`mini/js/webcam.js`)
- **Database:** SQLite (`db.sqlite3`)

## Project Structure

```text
.
├── django_miniproject/   # Django project settings, URLs, WSGI/ASGI config
├── mini/                 # Core app: views, OCR/TTS pipelines, templates, webcam JS
│   ├── views.py          # Request handlers for visual, traveler, and student modes
│   ├── miniproject.py    # Standalone OCR + translation + TTS prototype script
│   ├── js/webcam.js      # Browser webcam capture script
│   └── templates/mini/   # HTML templates (home, about, help, visuals2, traveller, helpstudent)
├── media/                # Sample images
└── manage.py             # Django CLI entry point
```

## Getting Started

1. **Clone the repository:**
   ```bash
   git clone https://github.com/rvira/anubhav-image-to-speech.git
   cd anubhav-image-to-speech
   ```

2. **Install dependencies:**
   ```bash
   pip install django easyocr opencv-python matplotlib gtts playsound translate
   ```

3. **Run database migrations and start the development server:**
   ```bash
   python manage.py migrate
   python manage.py runserver
   ```

4. **Open in browser:**
   Visit `http://127.0.0.1:8000/`.

> **Note:** The current `mini/views.py` handlers read captured images from `C:\Users\DELL\Downloads\` (`help.png`, `traveller.png`, `student.png`) as configured during development; update those paths if running on macOS/Linux or a custom download directory.
