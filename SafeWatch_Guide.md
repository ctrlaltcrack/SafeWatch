# SafeWatch v3.2: How to Run It and How to Explain It

## Part 1: Running the project on your laptop (Flask server and web dashboard)

### What you need
- Windows laptop with **Python 3.10–3.14**. When installing it, tick **"Add Python to PATH"**.
- Internet access **only the first time**, to download the Python packages.
- A webcam (optional; there's also a built-in test video camera).

### Option A: One click (easiest)
1. Open the folder `SafeWatch_v3.2_Offline_Final`.
2. Double-click **`START_SAFEWATCH.bat`**. It does three things:
   - `[1/3]` creates a virtual environment in `LK\.venv` (first run only)
   - `[2/3]` installs the packages from `LK\requirements.txt` (first run only, about 1–2 minutes)
   - `[3/3]` starts the server (`LK\run_flask.py`)
3. Wait until the window shows the **MOBILE APP CONNECTION** banner.
4. Open **http://127.0.0.1:8000/login** in Chrome or Edge.

### Option B: Manual (PowerShell), handy for showing your mentor the steps
```powershell
cd "C:\Users\AKSHARA\OneDrive\Desktop\SafeWatch_v3.2_Offline_Final\LK"
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python run_flask.py
```

### Logins
| Role | Username | Password | Admin PIN |
|---|---|---|---|
| Admin | `Admin` | `Admin@123` | `1234` |
| Viewer | `viewer` | `viewer123!` | – |

### Demo flow inside the web dashboard
1. **Dashboard → Start Live** turns the camera on (cameras start in *standby*).
2. **Live Monitor** shows the video with face boxes and names (5 people are already enrolled: Pavan, Chetan, Ganu, Ram, Shlok).
3. When someone unknown appears, a snapshot is saved and an alert is raised. The person is auto-logged as **Visitor #N** in **Visitors**.
4. **Events / Alerts** have searchable history. **Storage** shows retention (30 days). **Camera Settings** lets you draw entry/exit zones.

To stop the server, press `Ctrl + C` in the window.

---

## Part 2: The offline APK (`release_apk\SafeWatch-v3.2-offline-standalone.apk`)

> [!IMPORTANT]
> This APK is **standalone**: it does **not** need the laptop server. All AI and data stay on the phone. (`CLIENT_QUICK_START_v3.2.md` describes entering a Server URL; that applies to the server-connected build, not this one.)

### Install
1. Copy the APK (about 185 MB) to your Android phone (USB cable, Google Drive, WhatsApp "Document", etc.). Requires **Android 7.0+** (minSdk 24).
2. Tap the APK. When asked, allow **"Install unknown apps"** for your file manager or browser.
3. Open **SafeWatch**. The login screen shows **"OFFLINE ON-DEVICE AI • v3.2 (NO SERVER)"**.
4. Log in with `Admin` / `Admin@123`.
5. Go to **Cameras → Mobile Camera** and grant camera permission. The phone now detects and recognises faces by itself, even in airplane mode.

### How "offline" works (good point to explain)
- The Flutter app normally calls REST APIs (`/api/...`) over HTTP using the **Dio** library.
- In this build an **`OfflineApiInterceptor`** catches every API call *before* it leaves the phone and answers it from a **local SQLite database** (`sqflite`). The UI code doesn't know there's no server.
- Face AI runs natively in Kotlin (`OnDeviceFaceEngine.kt`):
  - **Google ML Kit** detects faces and landmarks, and checks eye-open liveness.
  - **ONNX Runtime** runs the **SFace** model, which turns each face into a 128-number "embedding".
  - Embeddings are compared with the enrolled people bundled in `enrolled_model_v2.json`.
- Flutter talks to Kotlin through a **MethodChannel** (Flutter's bridge to native Android code).

---

## Part 3: Architecture at a glance

```mermaid
flowchart LR
    CAM["Camera: webcam / test video / RTSP / phone"] --> CS["CameraStream (OpenCV)"]
    CS --> PIPE["SafeWatchPipeline (background thread)"]
    PIPE --> DET["Face detection (YuNet / Haar)"]
    DET --> REC["Face recognition (SFace + HOG-PCA-MLP)"]
    PIPE --> OBJ["Object detection (YOLOX / YOLOv8)"]
    OBJ --> TRK["Tracker + Tripwire zones"]
    REC --> TRK
    TRK --> BEH["Behaviour: loitering, running, tamper"]
    BEH --> ALERT["Alert intelligence (priority, dedup)"]
    ALERT --> DB[("SQLite (WAL)")]
    ALERT --> SSE["SSE live alerts to browser"]
    PIPE --> MJPEG["MJPEG live stream"]
    DB --> FLASK["Flask REST API + Jinja web pages"]
    FLASK --> WEB["Web dashboard"]
    FLASK --> APP["Flutter app (server mode)"]
```

**One-line summary for your mentor:**
*"SafeWatch is an AI surveillance system. A Python/Flask backend runs a computer-vision pipeline (OpenCV + deep-learning ONNX models + scikit-learn) on camera frames to recognise known people, flag unknown visitors, and detect objects or suspicious behaviour. Results are stored in SQLite and pushed live to a web dashboard and a Flutter Android app, which can also run fully offline using on-device ONNX models."*

---

## Part 4: Tech stack concepts (explained simply)

### Backend (Python)
| Concept | What it is | Where it's used in SafeWatch |
|---|---|---|
| **Flask** | Lightweight Python web framework. You map URLs to Python functions ("routes"). | `app/flask_app.py` (pages), `app/api/*.py` (JSON APIs) |
| **REST API** | URLs that return JSON, using methods like GET (read), POST (create), PUT (update), DELETE (delete). | e.g. `GET /api/events`, `POST /api/persons` used by the web pages and the mobile app |
| **Jinja templates** | HTML files with placeholders that Flask fills with data on the server. | `app/templates/*.html` |
| **SQLite + WAL mode** | A database stored in one file (`safewatch.db`), with no separate DB server. WAL (write-ahead log) lets readers and a writer work at the same time. | `app/db/` |
| **Migrations** | Versioned scripts that upgrade the DB schema safely (v1 to v7) without losing data. | `app/db/migrations.py` |
| **Threads** | The vision pipeline and the retention cleaner run in background threads while Flask serves requests. | `run_flask.py` |
| **Authentication & RBAC** | Passwords hashed with **bcrypt**. Role-Based Access Control means Admin can change things and Viewer can only view. Tokens are used by the mobile app. | `app/api/auth.py` |
| **MJPEG streaming** | Live video sent as a continuous stream of JPEG images over HTTP. Simple, and works in any `<img>` tag. | `/stream/live` |
| **SSE (Server-Sent Events)** | A one-way live channel from server to browser, used to push alerts instantly without refreshing. | `/api/live/events` |
| **Encryption** | The `cryptography` library encrypts snapshot images on disk (privacy of biometric data). | `app/vision/crypto.py` |
| **Retention** | Events and snapshots older than N days (default 30) are deleted automatically. Supports "legal hold". | `app/api/retention.py` |
| **Deployment** | **WSGI** (production server interface), **Docker** (container), **Nginx** (HTTPS reverse proxy), **systemd** (auto-start on Linux). | `wsgi.py`, `Dockerfile`, `deploy/` |

### Computer vision & AI
| Concept | Simple explanation | In SafeWatch |
|---|---|---|
| **OpenCV** | The standard library for image and video processing: reading cameras, resizing, drawing boxes, running DNN models. | Everywhere in `app/vision/` |
| **Face detection vs. recognition** | *Detection* finds **where** a face is (a box). *Recognition* decides **who** it is. | Detection: YuNet ONNX / Haar cascades. Recognition: classifier |
| **Haar cascade** | An old, fast, classical detector built from simple light/dark patterns. Used as a fallback. | `data/cascades/*.xml` |
| **YuNet** | A small deep-learning face detector (ONNX). | `models/dl/face_detection_yunet_2023mar.onnx` |
| **Embedding (SFace)** | A neural network converts a face into a **128-number vector**. Faces of the same person give vectors that point in a similar direction. | `face_recognition_sface_2021dec.onnx` |
| **Cosine similarity** | Measures the angle between two vectors (1 = identical). If similarity is above a threshold it's a match; otherwise **unknown**. | Threshold is auto-calibrated in `classifier.py` |
| **HOG** | Histogram of Oriented Gradients: a classical hand-crafted description of edges and shapes in the face. | Classical branch |
| **PCA** | Principal Component Analysis: compresses thousands of HOG features into fewer, keeping 95% of the information. | `sklearn.decomposition.PCA` |
| **MLP** | Multi-Layer Perceptron, a basic neural network classifier (scikit-learn). | `MLPClassifier` on PCA features and on SFace features |
| **Hybrid / fusion** | SafeWatch combines **deep (SFace)** and **classical (HOG-PCA-MLP)** results for more reliable decisions. | `SafeWatchFaceRecognizer` |
| **Open-set recognition** | The model must say "unknown" for people it was never trained on, not just pick the closest enrolled person. | Unknown leads to a Visitor entry and an alert |
| **Liveness / anti-spoof** | Checks that it's a real face, not a photo (e.g. blinking, texture). | `anti_spoof.py`, ML Kit eye-open on mobile |
| **Object detection (YOLO)** | "You Only Look Once": a single neural-network pass that outputs boxes and classes (person, car, dog…). | YOLOX ONNX (640×640), optional YOLOv8 |
| **NMS** | Non-Maximum Suppression removes duplicate overlapping boxes for the same object. | Class-aware NMS in detector |
| **Tracking** | Gives each person or object an ID across frames so one person = one track (IoU matching, grace period). | `tracker.py`, `object_tracker.py` |
| **Voting over N frames** | The identity is decided by majority over 5 frames to avoid flicker. | `VOTING_N_FRAMES=5` |
| **Tripwire / zones** | A user-drawn line or polygon. Crossing it in a direction creates an entry/exit event. | `tripwire.py`, Camera Settings |
| **Behaviour analysis** | Rules plus a small MLP on **MediaPipe pose** landmarks detect loitering (>8 s), running, and camera tampering (too dark, too bright, blurred). | `behavior.py`, `behavior_mlp.pkl` |
| **ONNX** | An open model format, so a model trained in PyTorch or another framework can run anywhere (OpenCV, Android). | All `.onnx` files |

### Mobile (Flutter)
| Concept | Simple explanation |
|---|---|
| **Flutter / Dart** | Google's UI toolkit: one Dart codebase builds Android, iOS, web, and desktop apps. |
| **Widgets** | Everything on screen is a widget (button, list, screen). |
| **Riverpod** | State management: controllers hold app data, and screens rebuild automatically when it changes. |
| **go_router** | Navigation between screens using routes. |
| **Dio + Interceptors** | HTTP client. Interceptors are middleware that can add the auth token, or (offline build) answer requests locally. |
| **Feature-first structure** | `lib/features/<feature>/data` (repository = data access) and `presentation` (controller + screen). A clean architecture pattern. |
| **sqflite** | SQLite database on the phone. |
| **flutter_secure_storage** | Stores the login token encrypted (Android Keystore). |
| **MethodChannel** | The bridge from Dart to native Kotlin code, used to run ML Kit and ONNX Runtime. |
| **ML Kit / ONNX Runtime** | Google's on-device face detector, and Microsoft's engine for running ONNX models on the phone. |

---

## Part 5: Questions your mentor may ask

1. **Why Flask and not Django?** It's lightweight, which suits an API and a vision loop. It needs no heavy ORM and is easy to run offline on a laptop.
2. **Why SQLite?** It needs no server, it's a single file, it's portable, and WAL mode handles concurrent reads. For multi-site scale you would move to PostgreSQL.
3. **How does it know someone is unknown?** The SFace embedding is compared to enrolled people with cosine similarity. If the best score is below the calibrated threshold, or the margin over the runner-up is too small, the person is classed as unknown.
4. **How is a new person added?** Enrollment captures about 10–20 face samples with quality checks (blur, pose, lighting). The model is then retrained, saved as a new version (`model_v1/v2/v3.pkl`), and you can roll back to an older version.
5. **How do you avoid alert spam?** Tracking with IDs, voting over frames, deduplication windows, and one snapshot per unknown person.
6. **Privacy?** Everything runs offline (no cloud). Snapshots are encrypted, data is auto-deleted after 30 days, access is role-based, and passwords are hashed with bcrypt.
7. **Known limitation?** The YOLOX object model sometimes labels people as animals (dog/cat). Retraining with *hard negatives* (person-only images with empty labels) is in progress. See `SafeWatch_Model_Status_README.md`. Being honest about this is a strength.
8. **What's the difference between the web app and the APK?** The web dashboard needs the laptop server. The offline APK runs everything on the phone using SQLite and on-device ONNX.

> [!TIP]
> For the demo: start the server, log in, press **Start Live**, show recognition of an enrolled face, then show an unknown face creating a Visitor and an alert. Then switch the phone to airplane mode and show the APK still recognising faces offline.
