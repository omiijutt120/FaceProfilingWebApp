# Face Profiling Web App

A Flask and OpenCV web application that accepts an image from the browser, detects a face and eyes, and returns simple visual measurements and a generated profile summary.

## Features

- Browser-based image capture/upload flow
- Face and eye detection with OpenCV Haar cascades
- JSON response for measurements and profile output
- Annotated processed image returned to the frontend

## Project Structure

```text
face-profiling-web-app/
- app.py
- requirements.txt
- Face_Profiling_Web_App_Report.docx
- templates/
  - index.html
```

## Setup

```bash
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
python app.py
```

Open:

```text
http://127.0.0.1:5000
```

## Notes

This is a classroom computer vision project. The profile labels are generated from simple image measurements and should be treated as a demonstration, not a scientific personality assessment.
