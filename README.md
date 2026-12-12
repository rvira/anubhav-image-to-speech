# Anubhav

An assistive learning and navigation web application built with Django, EasyOCR, translation, and Google Text-to-Speech (gTTS) to help visually impaired users, travelers, and students interact with text and math in real-world images.

## About

**Anubhav** focuses on accessibility and social impact by turning camera-captured images into spoken audio, translated speech, and computed answers through a unified web interface:

- **For Visually Impaired Users (`/mini/visual/`):** Captures an image from the webcam, extracts printed or handwritten text using **EasyOCR**, and reads it aloud using **gTTS** (`music.mp3` via `playsound`).
- **For Travelers (`/mini/traveller/`):** Captures signage or text in an unfamiliar environment, extracts the text with **EasyOCR**, translates it into the target language (e.g., Marathi via `translate`), and speaks the translation aloud with **gTTS**.
- **For Students (`/mini/helpstudent/`):** Captures a mathematical expression from an image via **EasyOCR**, evaluates the arithmetic expression, and speaks the full equation and answer (`<expression>=<result>`) using **gTTS**.

## Working Prototype

| Landing Page (`/mini/`) | Image Capture & Convert UI (`/mini/visual/`) |
| :---: | :---: |
| ![Anubhav Landing Page](docs/screenshots/home.png) | ![Anubhav Capture UI](docs/screenshots/visual.png) |

## Tech Stack

- **Backend:** Python, Django (`django_miniproject`, `mini`)
- **OCR & Image Processing:** EasyOCR, OpenCV (`cv2`), Matplotlib
- **Text-to-Speech & Translation:** gTTS (Google Text-to-Speech), `playsound`, `translate`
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
├── docs/screenshots/     # Screenshots of the running Django prototype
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

3. **Run database migrations and start the server:**
   ```bash
   python manage.py migrate
   python manage.py runserver
   ```

4. **Open in browser:**
   Visit `http://127.0.0.1:8000/mini/`.

> **Note:** The current `mini/views.py` handlers read captured images from `C:\Users\DELL\Downloads\` (`help.png`, `traveller.png`, `student.png`) as configured during development; update those paths if running on macOS/Linux or a custom download directory.
