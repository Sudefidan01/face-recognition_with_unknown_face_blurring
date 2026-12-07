# Face Recognition & Selective Anonymization System

A real-time **privacy-preserving face recognition system** built with **Python and OpenCV** (Computer Vision course project).
It detects faces in a live webcam stream, recognizes people registered in the system, and **automatically blurs everyone else**.

Instead of blurring every face, the system applies **selective anonymization**: registered users stay visible with their name,
unknown people are anonymized with Gaussian blur. Example use case: an office camera where employees are visible but visitors stay anonymous.

## How It Works
```
Webcam frame → MTCNN face detection → crop each face → ArcFace embedding (ONNX)
            → cosine similarity with registered faces → ≥ threshold ? show name : Gaussian blur
```
1. **Enrollment:** `capture_face.py` opens the webcam; press **SPACE** to save a photo into `known_faces/`. The file name is used as the person's name.
2. **Gallery:** At start-up, a face is cropped from each registered photo (with 20% padding) and converted into an embedding.
3. **Detection:** Every frame, **MTCNN** finds faces; low-confidence detections (< 0.70) are discarded.
4. **Recognition:** Each face is resized to 112×112, normalized and passed to **ArcFace (ONNX Runtime)**. The L2-normalized embedding is compared with the gallery using **cosine similarity**.
5. **Decision:** If the best similarity is above the threshold, the person is shown with name and score; otherwise the face is blurred.
6. **Safety by default:** Very small or unreliable face crops are treated as unknown and blurred.
7. Live **FPS** and blur status are displayed on screen.

## Project Structure
```
capture_face.py                 # Register a person with the webcam
face_anonymization/
  config.py                     # Camera, threshold, blur strength, display options
  detection/mtcnn_detector.py   # MTCNN face detector
  recognition/base.py           # Abstract FaceRecognizer interface
  recognition/arcface_onnx.py   # ArcFace (ONNX) recognizer – cosine similarity
  recognition/fr_dlib.py        # Alternative dlib recognizer – 128-D encodings, Euclidean distance
  anonymization/blur.py         # Gaussian blur on the face region
  pipeline/webcam.py            # Real-time main loop
face-detection-haar-mtcnn.py    # Early prototype: blur all detected faces
face_detection_haarcascade.py   # Early prototype: MTCNN + dlib recognition
```
The recognition layer uses a common abstract interface, so the recognition model (ArcFace or dlib) can be swapped without changing the pipeline.

## Tech Stack
Python · OpenCV · MTCNN · ArcFace · ONNX Runtime · NumPy · dlib / face_recognition (alternative recognizer)

## Design Decisions
- **MTCNN instead of Haar Cascade:** Haar Cascade was considered, but it is weak with side faces and poor lighting.
- **Strict threshold (`AUTH_THRESHOLD` in `config.py`):** In a privacy system, wrongly *revealing* a stranger is worse than wrongly blurring a registered user, so the threshold is kept strict.
- **ONNX model format:** Runs the ArcFace model without depending on the training framework.

## How to Run
```bash
pip install -r requirements.txt
python capture_face.py                       # register yourself
python -m face_anonymization.pipeline.webcam # start the system (press q to quit)
```
The ArcFace ONNX model must be placed at `models/arcface.onnx`. Datasets, registered photos and model files are **not included**
for privacy and size reasons (see `KURULUM_TALIMATLARI.md`).

## Limitations & Future Work
- Detection + recognition run on every frame on CPU, which limits FPS → detect every N frames and track faces in between
- Threshold was tuned manually → build an evaluation set and measure accuracy, false acceptance and false rejection rates
- Accuracy drops with extreme lighting, occlusion and sharp angles → register several photos per person
- Gaussian blur may not resist advanced re-identification → stronger anonymization (pixelation / solid mask)

## What I Learned
- The difference between face *detection* and face *recognition*
- Embedding-based recognition and similarity thresholds
- Building a real-time computer vision pipeline with a modular architecture
- Privacy-by-design thinking in AI systems
