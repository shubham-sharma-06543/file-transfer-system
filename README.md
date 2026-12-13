# File Transfer System

A small app that receives a file from someone over the web. You run it, share the page link, and the file they upload is saved on your machine. A window on screen logs each upload and reads it out loud when a file arrives.

Built with Python, Flask and PyQt5.

## How to run

Install the dependencies, then start the app:

```
pip install flask pyqt5 pyttsx3 pygame
python app.py
```

The Flask page runs on port 5000, so the link you share is your machine's address at that port.

## Where files go

Files are saved to `uploads/<their name>/`, next to `app.py`. Uploads up to 20 GB are accepted, and a file with the same name is kept as `name (2).ext` instead of being overwritten.
