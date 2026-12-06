# EmoDet

A webcam demo that finds faces and scores their facial expression, in the browser or in a desktop window.

[![Python 3.10 | 3.11](https://img.shields.io/badge/python-3.10%20%7C%203.11-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Flask](https://img.shields.io/badge/Flask-3.x-000000?logo=flask&logoColor=white)](https://flask.palletsprojects.com/)
[![OpenCV](https://img.shields.io/badge/OpenCV-4.x-5C3EE8?logo=opencv&logoColor=white)](https://opencv.org/)
[![DeepFace](https://img.shields.io/badge/DeepFace-0.0.93%2B-FF6F00)](https://github.com/serengil/deepface)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

[![EmoDet web interface detecting one face and showing expression scores](docs/media/emodet-preview.jpg)](docs/media/emodet-demo.gif)

[Watch the short GIF](docs/media/emodet-demo.gif) (160 KB)

This capture comes from the running Flask app. A synthetic portrait was fed to the browser instead of a webcam, so no real person appears (this test setup is also why the start button reads "Start synthetic demo"). The face box, scores and timing are real output for that one image. They are not a measure of model accuracy.

## Features

- **Two front ends, one detector.** A Flask web app and an OpenCV desktop app share the same `EmotionDetector` class.
- **Seven expression labels.** Each detected face gets a score for angry, disgust, fear, happy, sad, surprise and neutral, plus the top label.
- **Several faces per frame.** Every face gets its own box and label. The web side panel follows the largest face.
- **Camera stays in the browser.** The web page captures frames with `getUserMedia()` and sends downscaled JPEGs to the server. The server never opens a camera.
- **Adjustable load.** The web UI has an analysis-rate slider (200 to 1500 ms). The desktop app can analyze every Nth frame (`--skip`).
- **Swappable face detector.** Choose `opencv` (default), `ssd`, `mtcnn`, `retinaface` or `mediapipe`.
- **Snapshots and recording.** Save annotated snapshots from either app, or record the desktop view to a video file.

## Quick start

You need Python 3.10 or 3.11 and a webcam. Installing DeepFace also installs TensorFlow, which is a large download (several hundred MB). The first run downloads the expression model and caches it.

```sh
git clone https://github.com/khurik662/emodet.git
cd emodet
python3.11 -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
python -m pip install -r requirements.txt
```

### Browser

```sh
python -m flask --app app run --host 127.0.0.1 --port 5000
```

Open <http://127.0.0.1:5000>, choose **Start Camera** and allow camera access. `GET /health` returns `{"status": "ok"}` when the server is up. Loading the model can take 10 to 30 seconds before the server starts answering.

`python app.py` also works, but it listens on all network interfaces (`0.0.0.0`). Use it only on a network you trust. Browsers allow camera access only on `localhost` or over HTTPS.

### Desktop

```sh
python main.py
python main.py --camera 1 --skip 3        # another camera, analyze every 3rd frame
python main.py --backend retinaface       # a slower, stronger face detector
python main.py --save demo.mp4            # record the annotated view
python main.py --help                     # all options
```

Keys: **Q** or **Esc** quits, **S** saves a snapshot to `screenshots/`, **P** pauses and resumes.

The `mediapipe` backend needs an extra package: `pip install mediapipe`.

## Architecture

```mermaid
flowchart LR
    browser["Browser page<br/>webcam, overlays, scores"] -- "POST /analyze<br/>JPEG frame" --> flask["app.py<br/>Flask server"]
    flask -- "JSON<br/>boxes and scores" --> browser
    flask --> det["detector.py<br/>EmotionDetector"]
    desktop["main.py<br/>OpenCV webcam and window"] --> det
    det --> df["DeepFace<br/>face detector and<br/>expression model"]
```

| Component | Role |
| --- | --- |
| [`detector.py`](detector.py) | `EmotionDetector`: runs DeepFace on a BGR frame and returns a box, the top label and all seven scores (0 to 1) for each face. Also draws annotations for the desktop app. |
| [`app.py`](app.py) | Flask server. Serves the page, analyzes frames sent to `POST /analyze`, and answers `GET /health`. Uploads are capped at 8 MB. |
| [`main.py`](main.py) | Desktop app. Reads the webcam with OpenCV, draws boxes, labels and score bars, and handles snapshots and recording. |
| [`templates/`](templates) and [`static/`](static) | The browser page: camera controls, overlay drawing, score bars and stats. Plain HTML, CSS and JavaScript. |
| [`docs/`](docs) | Poster and presentation (PDF and PPTX) with the Node scripts that generate them. |

`POST /analyze` takes `{"image": "data:image/jpeg;base64,..."}` and returns:

```json
{
  "ok": true,
  "detections": [
    {
      "bbox": [182, 64, 150, 150],
      "dominant_emotion": "happy",
      "dominant_score": 0.92,
      "emotions": { "angry": 0.01, "disgust": 0.0, "fear": 0.01, "happy": 0.92,
                    "sad": 0.01, "surprise": 0.02, "neutral": 0.03 }
    }
  ],
  "frame_size": [480, 270]
}
```

`bbox` is `[x, y, width, height]` in pixels of the submitted frame. The numbers above are only an example.

Expression scores come from DeepFace's facial expression model, which was trained on the FER-2013 dataset. This project does not train or fine-tune any model.

## Project structure

```
emodet/
├── app.py                  Flask web app
├── main.py                 OpenCV desktop app
├── detector.py             Shared EmotionDetector class
├── requirements.txt
├── templates/
│   └── index.html          Web page
├── static/
│   ├── css/style.css
│   └── js/app.js           Camera capture, requests and overlays
├── docs/
│   ├── media/              README preview image and GIF
│   ├── poster.pdf / .pptx
│   ├── presentation.pdf / .pptx
│   ├── build_poster.js
│   └── build_presentation.js
├── LICENSE
└── README.md
```

`screenshots/` is created by the desktop app when you save a snapshot. It is ignored by git.

To rebuild the poster or presentation, install `pptxgenjs`, `react`, `react-dom`, `react-icons` and `sharp` with npm, then run `node docs/build_poster.js` or `node docs/build_presentation.js`. The `.pptx` file is written next to the script.

## Troubleshooting

| Problem | What to try |
| --- | --- |
| `Could not open camera 0` | Close other apps that use the webcam, or try `--camera 1`. |
| The browser does not ask for camera access | Open the page on `localhost` or `127.0.0.1`, or serve it over HTTPS. |
| `No module named 'deepface'` | Activate the virtual environment and run `pip install -r requirements.txt` again. |
| TensorFlow or CUDA warnings | Usually harmless on a CPU-only machine. |
| Low frame rate | Raise `--skip` or the analysis interval, use the `opencv` backend, or lower the resolution. |

## Responsible use

EmoDet is a learning project. It labels visible facial expressions. It does not read what anyone feels, and a score should not be treated as evidence of someone's emotional state. Results vary with lighting, camera angle, occlusion, and the person's face and culture, and models trained on FER-2013 can be less reliable for some groups of people than for others.

Only point the camera at people who have agreed to it. Do not use this project to make decisions about people, for example in hiring, education, policing or health care. The web app sends frames to the Flask server and keeps no copies, but snapshots and recordings you save stay on disk until you delete them.

## License

[MIT](LICENSE). DeepFace, TensorFlow, OpenCV and Flask are separate projects with their own licenses. The pretrained model weights are downloaded by DeepFace at run time and are not part of this repository.
