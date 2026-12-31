# SafeWatch v3.2 — Complete Spoon-Fed Presentation & Explanation Script
*(From Raw Data → Jupyter Notebook → Python Server → `generate_apk_file.py` → Offline Android APK)*

> **How to use this document:**  
> You do **NOT** need to memorize technical jargon. Just follow **Part 1 to Part 15** in order.  
> Every section tells you:
> 1. **WHERE TO GO** (exact folder & filename)
> 2. **WHAT TO SAY** (word-for-word simple English you can read to faculty or students)
> 3. **1-LINE MEANING** of every technical word/abbreviation so you never get stuck if someone asks *"What does that stand for?"*

---

## Quick 1-Line Dictionary (Every Abbreviation & Term Explained Simply)

Keep this cheat-sheet handy before you start:

| Term / Abbreviation | Full Form | 1-Line Simple Explanation (Say This!) |
|---|---|---|
| **IPYNB** | Interactive Python Notebook | A Jupyter file that mixes English notes, Python code, and output charts in one step-by-step page. |
| **ONNX** | Open Neural Network Exchange | A universal file format (`.onnx`) that lets an AI model run anywhere — on a Windows laptop OR inside an Android phone. |
| **Haar Cascade** | Viola–Jones Haar-like Feature Cascade | An old, fast 2001 face-finding method that looks for simple light/dark boxes; struggles when a head tilts. |
| **YuNet** | Lightweight Anchor-Free Face Detection CNN | A modern deep-learning face detector (`face_detection_yunet_2023mar.onnx`, 227 KB) that finds faces AND 5 facial points (eyes, nose, mouth). |
| **HOG** | Histogram of Oriented Gradients | A classical math method that describes a face by measuring edge directions (shapes of eyes, nose, jaw). |
| **PCA** | Principal Component Analysis | A data-compression tool that shrinks 9,248 HOG numbers down to ~52 important numbers without losing key face details. |
| **FFNN / MLP** | Feedforward Neural Network / Multi-Layer Perceptron | A basic neural network classifier that learns patterns from numbers to guess which person a face belongs to. |
| **SFace** | Sigmoid-Constrained Hypersphere Face Recognition | A deep-learning model (`face_recognition_sface_2021dec.onnx`, 38.7 MB) that turns any face into a unique **128-number fingerprint (embedding)**. |
| **Embedding** | 128-D Feature Vector | A list of 128 numbers representing a face; two photos of the same person produce almost identical numbers. |
| **Cosine Similarity** | Angle Similarity Score (0 to 1) | Measures how close two face fingerprints are; if the score is below our threshold (`0.41`), the person is marked **Unknown**. |
| **CLAHE** | Contrast Limited Adaptive Histogram Equalization | A smart lighting-fix filter that brightens dark shadows without over-brightening already-bright areas of a face. |
| **Open-Set vs Closed-Set** | Unknown-Aware vs Known-Only Recognition | *Closed-set* assumes everyone is known. *Open-set* can say **"Unknown / Stranger"** when someone is not in the database. |
| **FAR / FRR** | False Acceptance Rate / False Rejection Rate | **FAR** = stranger wrongly allowed in (ours is **0.00%**). **FRR** = known person wrongly rejected (**3.57%**). |
| **Flask** | Python Micro Web Framework | A lightweight Python tool that turns our Python functions into web pages and JSON APIs on port `8000`. |
| **SQLite (WAL)** | SQLite Database with Write-Ahead Logging | A single-file database (`safewatch.db`) that needs no separate DB server and lets reading & writing happen at the same time. |
| **RBAC** | Role-Based Access Control | Permission rules: **Admin** can add/delete/change settings; **Viewer** can only watch. |
| **bcrypt** | Password Hashing Algorithm | Scrambles passwords into unreadable hashes so nobody can steal plain-text passwords from the database. |
| **APK** | Android Package Kit | The installable Android app file (`SafeWatch_v3.2_Offline_Standalone.apk`). |
| **Flutter / Dart** | Google's Cross-Platform UI Framework | The code (`mobile/safewatch_mobile/lib/`) used to build the Android app's screens and menus. |
| **Kotlin** | Native Android Programming Language | Used in `OnDeviceFaceEngine.kt` to run Google ML Kit and ONNX Runtime directly on the phone's processor. |
| **MethodChannel** | Flutter-to-Android Bridge | A pipe that sends live camera frames from Flutter (Dart) to native Android (Kotlin) for fast AI recognition. |
| **sqflite** | SQLite Plugin for Flutter | Stores all events, alerts, people, and visitors inside the phone's own local database (zero internet needed). |
| **ML Kit** | Google On-Device Machine Learning SDK | Runs on the Android phone to detect faces, 5 landmarks, and eye-open liveness check. |
| **YOLOX / YOLO** | You Only Look Once (Object Detector) | An AI model that detects objects like people, cars, dogs, or cats in a single fast pass. |

---

## SLIDE 1 — Introduction: What Is This Project?

**SAY THIS OUT LOUD:**
> "Good morning/afternoon everyone. Our project is called **SafeWatch v3.2 — an Offline AI Surveillance System**.  
> In simple words, SafeWatch watches a live camera feed, recognizes **known/enrolled people** by name, automatically flags **unknown strangers as Visitors** with a photo and alert, and protects all data locally without needing cloud internet.  
> Today I will show you the complete journey in 4 clear stages:  
> 1. **Our Face Data & Jupyter Notebook (`.ipynb`)** — where we train and test the AI model.  
> 2. **Previous Paper vs. Our New Model** — what failed in the old paper and how we fixed it.  
> 3. **Running the Python Web Server** — how to open the folder, install packages, and start the dashboard.  
> 4. **Building & Using the Offline Android APK** — running `python generate_apk_file.py` to generate the APK and walking through every screen inside the phone app."

---

## SLIDE 2 — Where Every File Lives (Project Folder Map)

**SHOW THIS FOLDER:** `SafeWatch_v3.2_Offline_Final\`

**SAY THIS OUT LOUD:**
> "First, let me show you where each important file is located so you know how the whole project is organized:
> - In the **main root folder** (`SafeWatch_v3.2_Offline_Final\`):
>   - `START_SAFEWATCH.bat` — 1-click file that installs Python packages and starts the laptop server.
>   - `generate_apk_file.py` — 1-command Python script that builds our standalone Android APK.
>   - `Lakshmi.docx` — our full academic thesis report with all math proofs and test results.
> - Inside the **`LK\` folder** (this is our Python AI & Web Backend):
>   - `SafeWatch_Face_Detection_Recognition_Pipeline.ipynb` — our Jupyter Notebook where data is loaded, preprocessed, trained, and tested.
>   - `run_flask.py` — the main Python file that starts the web dashboard and live camera AI.
>   - `safewatch.db` — the SQLite database storing users, enrolled people, events, and alerts.
>   - `app\face_samples\` — the folder containing the face photos of our 5 enrolled people.
>   - `app\vision\` — all 15 computer-vision Python files (face detector, recognizer, tracker, encryption).
>   - `app\api\` — all REST API files for login, cameras, events, alerts, enrollment, and settings.
> - Inside **`mobile\safewatch_mobile\`** — the Flutter + Kotlin source code for the Android app.
> - Inside **`release_apk\`** — where the final generated **`SafeWatch_v3.2_Offline_Standalone.apk`** is saved."

---

## SLIDE 3 — Previous Paper vs. Our New Model (Drawbacks Cleared)

**SAY THIS OUT LOUD (Follow this exact Previous → Problem → Proposed → Why structure):**
> "Our project improves upon a published IEEE Access base paper: **M. Awais et al. (2019), 'Real-Time Surveillance Through Face Recognition Using HOG and Feedforward Neural Networks'**.  
> Let me clearly explain **what they used**, **why they used it**, **what went wrong**, and **what our proposed SafeWatch model does instead**:"

### 1. Face Detection: Haar Cascade (Old) vs. YuNet ONNX (Ours)
- **Previous Model:** **Haar Cascade** — an old classical detector that scans light/dark rectangles.
- **Why they used it:** It is very fast on weak CPUs.
- **Drawback:** It gives only a rough box with **no face alignment** and misses tilted or shadowed faces (only **93.8%** detection on our test photos).
- **Proposed Model:** **YuNet (`face_detection_yunet_2023mar.onnx`)** — a tiny 227 KB deep-learning CNN detector.
- **Why we use it:** It achieves **100.0% detection** AND locates **5 facial landmarks** (two eyes, nose, two mouth corners) so we straighten tilted faces before recognizing them.

### 2. Lighting Fix: Global Histogram Equalization (Old) vs. CLAHE (Ours)
- **Previous Model:** **Global Histogram Equalization** — stretches brightness across the whole image at once.
- **Drawback:** Bright cheeks get washed out into white patches and shadows get noisy.
- **Proposed Model:** **CLAHE + 3×3 Denoising + Sharpness Quality Gate** (`preprocessor.py`).
- **Why we use it:** CLAHE adjusts contrast *locally* in small tiles, and our Laplacian sharpness gate automatically rejects blurry frames (**97.8% quality pass rate**).

### 3. Face Recognition: HOG + FFNN Softmax (Old) vs. Hybrid SFace + HOG-PCA-MLP + Dual-Gate Open-Set (Ours)
- **Previous Model:** **HOG + PCA + Feedforward Neural Network (FFNN)** with a standard **Softmax** output.
- **Why they used it:** HOG captures simple edge shapes and FFNN is easy to train on small lab datasets.
- **Drawback 1 (Open-Set Softmax Fallacy):** Softmax probabilities always add up to 100% across known people — so if a **stranger/intruder** walks in, the old model is *forced* to guess one of the known residents!
- **Drawback 2 (Rigid 25-Class Network):** Hardcoded to 25 people — you cannot enroll a new resident without redesigning the network.
- **Proposed Model:** **Hybrid Deep + Classical Model**: **SFace ONNX** (128-number deep face fingerprint) fused with **HOG-PCA** (52-number geometric features) + **Dual-Gate Open-Set Verification** (Cosine Similarity threshold `0.41` + runner-up margin check).
- **Why we use it:** Any unknown stranger fails the cosine gate and is safely rejected as **`Visitor #N (Unknown)`** with **0.00% False Acceptance Rate (FAR)**. Plus, new people can be enrolled live anytime (`model_v1 / v2 / v3.pkl`).

### 4. Real-Time Speed & Alerts: Frame-by-Frame 2.0s Latency (Old) vs. Stateful Tracker + 5-Frame Voting (Ours)
- **Previous Model:** Ran slowly (**2.0 seconds per face = 0.5 FPS**) and treated every frame separately → caused **alarm flooding** (hundreds of duplicate alerts for one person).
- **Proposed Model:** **MultiPersonTracker** (`tracker.py`) + **5-Frame Majority Voting** (`VOTING_N_FRAMES = 5`) + **Alert Deduplication** (~9.97 ms/face CPU).
- **Why we use it:** One person = one tracked ID, zero flickering names, and zero alert spam.

### 5. Honest Evaluation Metrics: Recall-Only (Old) vs. Full Biometric Suite (Ours)
- **Previous Paper Drawback:** They measured accuracy only as `TP / (TP + FN)` (strictly Recall), ignoring False Positives (strangers wrongly accepted).
- **Our Improvement:** We report **Closed-Set Accuracy, Open-Set Accuracy, FAR, FRR, HTER, F1-Score, and ROC-AUC**.

---

## SLIDE 4 — Our Dataset: What Data We Have & How It Is Stored

**SHOW THIS FOLDER:** `LK\app\face_samples\` and `LK\safewatch.db`

**SAY THIS OUT LOUD:**
> "Now let's look at our data.
> 1. **Enrolled Residents (Known Faces):** Stored in `LK\safewatch.db` (`persons` table) and `LK\app\face_samples\person_1` to `person_5`. We have **5 enrolled people** with **91 real face crops** (resized to 150×150 pixels):
>    - Person 1: **Pavan Bodas** (40 samples)
>    - Person 2: **Chetan** (11 samples)
>    - Person 3: **Ganu** (15 samples)
>    - Person 4: **Ram** (15 samples)
>    - Person 5: **Shlok** (10 samples)
> 2. **Unseen Impostor Probes (Unknown Faces):** We create **25 unseen negative face images** using `generate_impostor_variants()` in the notebook so we can test whether the model properly rejects strangers.
> 3. **Full-Frame Test Data:** 16 real full-frame photos in `LK\Photos\` (to test Haar vs. YuNet detection) and `test_video.mp4` (to test live video tracking).
> 4. **External Research Proof (in `Lakshmi.docx`):** We also validated our architecture on two standard public datasets — **AT&T ORL** (400 images, 40 people → **100% Open-Set Acc**) and **LFW** (500 unconstrained wild images, 25 people → **99.31% Open-Set Acc, 0.00% FAR**)."

---

## SLIDE 5 — What Is the IPYNB Notebook & How It Works Step-by-Step

**OPEN THIS FILE:** `LK\SafeWatch_Face_Detection_Recognition_Pipeline.ipynb`

**SAY THIS OUT LOUD:**
> "Next, let's open our Jupyter Notebook: `SafeWatch_Face_Detection_Recognition_Pipeline.ipynb`.  
> First, **what is an IPYNB file?** It stands for *Interactive Python Notebook*. Think of it as our AI laboratory where we run code cell-by-cell, check outputs, compare models, and verify accuracy *before* putting the model into the live app.  
> Our notebook has **8 clear sections across 20 cells**:
> - **Section 1 (Cells 1–2 — Setup):** Imports OpenCV, NumPy, and scikit-learn, and confirms our ONNX model files (`face_detection_yunet_2023mar.onnx` and `face_recognition_sface_2021dec.onnx`) are present.
> - **Section 2 (Cells 3–4 — Data Upload/Loading):** Queries `LK\safewatch.db` and loads all 91 face crops from `LK\app\face_samples\` plus 25 unknown impostor images.
> - **Section 3 (Cells 5–8 — Preprocessing & Detection):** Calls `preprocess_face()` (CLAHE + denoising) and `check_crop_quality()` (Laplacian sharpness, 89/91 = 97.8% pass). Then benchmarks `CascadeDetector` Haar (93.8%) vs. YuNet ONNX (100.0%).
> - **Section 4 (Cells 9–10 — Feature Extraction):** Runs two branches in parallel:
>   - Classical: `extract_hog_features()` → 9,248 numbers per face (3.25 ms).
>   - Deep: `extract_sface_embedding()` → 128-number L2-normalized fingerprint (23.09 ms).
> - **Section 5 (Cells 11–12 — Training 4 Models):** Splits our 91 samples using a **70% Train (63) / 30% Test (28)** stratified split + 25 impostors, and trains 4 progressive models:
>   - *Model 1:* Awais Baseline (HOG + PCA + FFNN)
>   - *Model 2:* Classical Enhanced (CLAHE + 95% SVD-PCA + D_PCA gate)
>   - *Model 3:* Deep Only (SFace 128-D + Cosine Gate)
>   - *Model 4:* **SafeWatch Hybrid** (`fuse_features()` combining 180-D features + `MLPClassifier(128, 64)` + Dual-Gate)
> - **Section 6 (Cells 13–15 — Testing & Accuracy):** Calls `evaluate_model()` and prints the full comparison table + charts.
> - **Section 7 (Cells 16–17 — Video Test):** Calls `detect_and_identify_frame()` on `test_video.mp4` (30 frames @ 17.6 FPS, 5-frame majority vote).
> - **Section 8 (Cells 18–19 — Live Webcam Demo):** Calls `run_live_webcam_monitor()` — if you change `RUN_LIVE_WEBCAM = True`, it opens your laptop camera live right inside the notebook!"

---

## SLIDE 6 — Explaining the Model Accuracy Honestly to Faculty

**SHOW CELL 14 OUTPUT IN THE NOTEBOOK:**

| Model Pipeline | Closed-Set Acc | Open-Set Acc | FAR (Strangers Accepted) | FRR (Known Rejected) | ROC-AUC |
|---|---:|---:|---:|---:|---:|
| **Model 1: Awais Baseline (2019)** | 92.86% | 92.45% | 0.00% | 14.29% | 0.9771 |
| **Model 2: Classical Enhanced** | 92.86% | 92.45% | 0.00% | 14.29% | 0.9386 |
| **Model 3: Deep Only (SFace)** | 100.00% | 98.11% | 0.00% | 3.57% | 1.0000 |
| **Model 4: SafeWatch Hybrid** | **100.00%** | **98.11%** | **0.00%** | **3.57%** | **1.0000** |

**SAY THIS OUT LOUD (This impresses faculty because it is honest!):**
> "Notice two things here:
> 1. Compared to the 2019 Awais Baseline, our SafeWatch Hybrid model jumps from **92.86% to 100% Closed-Set**, **92.45% to 98.11% Open-Set**, and cuts false rejections (FRR) by **4×** (from 14.29% down to 3.57%) with **0.00% False Acceptance Rate**.
> 2. **Why did we get 100% Closed-Set accuracy?** Let's be honest: our local demo dataset has **5 people (91 samples)**, so with fewer classes and clean aligned faces, SFace's 128-D deep embeddings separate all 5 people cleanly. To prove our model isn't just memorizing 5 people, we also tested **25 unseen impostors** (all rejected!) and validated on **AT&T ORL (40 people → 100%)** and **LFW (500 wild images → 99.31%)** in our thesis.
> 3. Finally, `SafeWatchFaceRecognizer.fit()` and `.save()` export the trained model as **`model_v2.pkl`** (for the Python server) and **`enrolled_model_v2.json`** (for the offline Android APK)."

---

## SLIDE 7 — Step-by-Step Installation & Running the Python Backend

**SHOW THIS IN POWERSHELL OR FILE EXPLORER**

**SAY THIS OUT LOUD:**
> "Now let's move from the notebook to the live application on our laptop.  
> **Prerequisite:** Python 3.10 to 3.14 installed on Windows (with *Add Python to PATH* checked).  
> There are two ways to run it:
> - **Option A (1-Click Easiest):** Open `SafeWatch_v3.2_Offline_Final\` and double-click **`START_SAFEWATCH.bat`**. It automatically creates the virtual environment (`LK\.venv`), installs all packages from `LK\requirements.txt`, and starts `LK\run_flask.py`.
> - **Option B (Manual PowerShell — Best to show faculty):**"

```powershell
# Step 1: Redirect (navigate) into the LK backend folder
cd "C:\Users\AKSHARA\OneDrive\Desktop\SafeWatch_v3.2_Offline_Final\LK"

# Step 2: Create and activate a clean Python virtual environment
python -m venv .venv
.\.venv\Scripts\Activate.ps1

# Step 3: Install all required libraries (OpenCV, Flask, scikit-learn, MediaPipe, bcrypt, cryptography)
python -m pip install -r requirements.txt

# Step 4: Run the main Python server file
python run_flask.py
```

**SAY THIS ABOUT `LK\run_flask.py`:**
> "When `python run_flask.py` starts, it executes 5 key functions:
> 1. `rebase_portable_paths()` — automatically fixes database paths for this laptop so `model_v2.pkl` and face samples work immediately.
> 2. `ensure_default_mobile_camera()` — registers the webcam, test video camera, and mobile camera in SQLite.
> 3. `get_lan_ips()` — prints the connection banner with our local URL (`http://127.0.0.1:8000/login`).
> 4. `_dispatch_alert()` — connects AI detections to live browser notifications (SSE).
> 5. `main()` — starts the background AI vision thread (`SafeWatchPipeline`), the 30-day retention cleaner, and the Flask web server.
>
> Now open Chrome/Edge → go to **`http://127.0.0.1:8000/login`** → log in with **`Admin`** / **`Admin@123`** (Admin PIN: `1234`, Viewer login: `viewer` / `viewer123!`)."

---

## SLIDE 8 — Key Backend Files & Functions (Cheat Sheet If Faculty Ask)

**SAY THIS OUT LOUD:**
> "If you ask where each feature is coded inside `LK\app\`, here is the exact map:
> - **`vision\pipeline.py` (`SafeWatchPipeline`)** — main background loop (`start()`, `stop()`, `retrain_model()`).
> - **`vision\detector.py` (`CascadeDetector`)** — finds faces & 5 landmarks (`detect_faces()`, `detect_yunet_landmarks()`).
> - **`vision\classifier.py` (`SafeWatchFaceRecognizer`)** — recognizes people (`fit()`, `predict()`, `save()`, `load()`).
> - **`vision\tracker.py` (`MultiPersonTracker`)** — tracks people across frames with IoU & 5-frame voting (`update()`, `apply_recognition_vote()`).
> - **`vision\anti_spoof.py` (`LivenessDetector.check_liveness()`)** — checks real face vs. printed photo.
> - **`vision\behavior.py` (`BehaviorAnalyzer.analyze_track_behavior()`)** — detects loitering, running, and camera tampering.
> - **`vision\tripwire.py` (`segments_intersect()`)** — detects crossing user-drawn entry/exit lines.
> - **`vision\crypto.py` (`encrypt_bytes()`, `save_snapshot_image()`)** — encrypts saved face snapshots on disk.
> - **`db\database.py` & `migrations.py`** — manages SQLite WAL database upgrades (v1 → v7).
> - **`flask_app.py` & `api\*.py`** — serves the web pages, MJPEG live video (`/stream/live`), SSE alerts (`/api/live/events`), and all REST APIs."

---

## SLIDE 9 — Generating the Offline Android APK (`python generate_apk_file.py`)

**SHOW THIS IN POWERSHELL FROM THE PROJECT ROOT:**

```powershell
# Step 1: Go to the main project root folder
cd "C:\Users\AKSHARA\OneDrive\Desktop\SafeWatch_v3.2_Offline_Final"

# Step 2: Run the APK generator script
python generate_apk_file.py
# (Tip for quick 5-second demo verification: python generate_apk_file.py --dry-run)
```

**SAY THIS OUT LOUD:**
> "Now let's see how our standalone offline Android APK is generated!  
> From the project root folder, we run **`python generate_apk_file.py`**.  
> Under the hood, this single Python command runs **5 automated steps**:
> 1. **`verify_project_assets()`** — checks that our AI model (`face_recognition_sface_2021dec.onnx`, 36.90 MB) and enrolled face database (`enrolled_model_v2.json`, 0.12 MB) are ready inside `mobile\safewatch_mobile\assets\models\`.
> 2. **`locate_flutter_executable()`** — finds the Flutter SDK on the machine.
> 3. **`run_flutter_pub_get()`** — installs all Flutter/Dart packages listed in `pubspec.yaml` (`dio`, `sqflite`, `flutter_riverpod`, `go_router`, `camera`, `flutter_secure_storage`).
> 4. **`build_release_apk()`** — runs `flutter build apk --release`, which compiles all 12 Flutter UI screens AND our native Kotlin AI engine (`OnDeviceFaceEngine.kt`) via Android Gradle.
> 5. **`package_and_verify_apk()`** — copies the compiled APK to **`release_apk\SafeWatch_v3.2_Offline_Standalone.apk`**, checks its file size, and prints its SHA-256 security checksum.
>
> To install on any Android 7.0+ phone: copy `SafeWatch_v3.2_Offline_Standalone.apk` to the phone, allow *Install unknown apps*, open SafeWatch, and log in with `Admin` / `Admin@123`."

---

## SLIDE 10 — How the APK Works 100% Offline (Even in Airplane Mode!)

**SAY THIS OUT LOUD:**
> "Faculty often ask: *'How can the Android APK work with ZERO laptop server and ZERO internet?'*  
> Here is the 4-layer architecture inside the APK:
> 1. **Layer 1 — Flutter UI (`lib\main.dart`, `lib\app\router.dart`):** Displays all 12 screens cleanly using `go_router` and `Riverpod` state management.
> 2. **Layer 2 — Offline Interceptor & Local DB (`offline_api_interceptor.dart` + `local_database_service.dart`):** Normally, Flutter calls `/api/...` over Wi-Fi using the **Dio** HTTP library. In our offline APK, `OfflineApiInterceptor` catches every API call *before* it leaves the phone and answers it from the phone's own local SQLite database (**sqflite**). Login tokens are encrypted in Android Keystore via `flutter_secure_storage`.
> 3. **Layer 3 — MethodChannel Bridge (`on_device_ai_service.dart` ↔ `MainActivity.kt`):** Sends raw NV21 camera frames straight from Flutter to native Android Kotlin with zero JPEG decoding (2–3× faster FPS).
> 4. **Layer 4 — Native Kotlin AI Engine (`OnDeviceFaceEngine.kt`):**
>    - **`initModel()`** loads `face_recognition_sface_2021dec.onnx` using **Microsoft ONNX Runtime**.
>    - **Google ML Kit** detects faces, 5 landmarks, and eye-open passive liveness.
>    - **`computeMotionScore()`** skips empty frames to save phone battery.
>    - Compares the 128-D face fingerprint against `enrolled_model_v2.json` right on the phone!"

---

## SLIDE 11 — APK Walkthrough (Part 1): Login, Dashboard & The 12-Item Menu List

**SHOW THE PHONE SCREEN / APK:**

**SAY THIS OUT LOUD:**
> "Let's walk through how a user operates the APK from start to finish:
> 1. **Login Screen (`login_screen.dart`):** Shows the badge **`OFFLINE ON-DEVICE AI • v3.2 (NO SERVER)`**. Enter `Admin` / `Admin@123`. Your role badge (`Admin` / `Viewer`) appears in the top bar.
> 2. **Surveillance Dashboard (`dashboard_screen.dart`):** The home screen shows:
>    - **Premises Status Banner** (Safe vs. Alert status)
>    - **Metric Summary Cards** (total enrolled people, cameras, today's events, unread alerts)
>    - **Camera Overview Card** (1-tap jump to live monitoring)
>    - **Recent Events & Recent Alerts** live lists.
> 3. **Bottom Navigation Bar (`dashboard_shell_screen.dart`):** 5 quick tabs — **Dashboard, Live Cameras, Events, Alerts, and Menu Drawer**.
> 4. **Complete 12-Item Side Menu List (`dashboard_shell_screen.dart`):**
>    1. **Surveillance Dashboard** (`/dashboard`)
>    2. **Live Cameras** (`/cameras`)
>    3. **Use Phone Camera** (`/cameras/mobile`)
>    4. **Forensic Snapshots** (`/snapshots`)
>    5. **Activity Events** (`/events`)
>    6. **Security Alerts** (`/alerts`)
>    7. **People & Access** (`/people`)
>    8. **Visitors Management** (`/visitors`)
>    9. **Biometric Enrollment** (`/enrollment`)
>    10. **Recognition Models** (`/models`)
>    11. **Server Messages** (`/messages`)
>    12. **System Settings (Data Security)** (`/settings`)"

---

## SLIDE 12 — APK Walkthrough (Part 2): Live Monitoring, Snapshots, Events & Alerts

**SAY THIS OUT LOUD:**
> "Here is how the 4 monitoring modules solve each security task inside the APK:
> - **Live Monitoring / Use Phone Camera (`mobile_camera_screen.dart`):** Opens the phone camera, draws live bounding boxes around faces, shows the recognized resident's name and confidence score in green, and frames any stranger in red as **`Visitor #N (Unknown)`**. You can switch between *AI Annotated Feed* and *Phone Preview + Boxes*.
> - **Forensic Snapshots (`snapshots_gallery_screen.dart`):** Every unknown detection or alert saves a watermarked full-frame evidence photo + a crisp 200×200 face portrait crop, viewable only through `authenticated_snapshot_view.dart`.
> - **Activity Events (`events_screen.dart`):** A searchable chronological log of every detection, entry/exit, and track session. Tapping any event opens `event_detail_dialog.dart` with timestamp, confidence, and snapshot.
> - **Security Alerts (`alerts_screen.dart`) & Messages (`messages_screen.dart`):** Categorizes alerts into **Critical, Important, and Info** with anti-spam cooldown deduplication (0 / 30 / 60 / 120 seconds). *Server Messages* supports two-way operator ↔ server messaging when connected."

---

## SLIDE 13 — APK Walkthrough (Part 3): How We Enter Data (People, Enrollment, Visitors, Models)

**SAY THIS OUT LOUD:**
> "Next, how do we enter new people and manage biometric data inside the APK?
> 1. **People & Access (`people_screen.dart`):** Tap **Add Person** (`create_person_dialog.dart`) to enter a resident's name and role. You can also edit (`edit_person_dialog.dart`), temporarily block/unblock (`block_person_dialog.dart`), or delete a profile.
> 2. **Biometric Enrollment (`enrollment_wizard_screen.dart`):** Guides you to capture **10–20 face samples** of that person with live quality checks (blur, lighting, head pose) and a duplicate-face warning (`duplicate_confirm_dialog.dart`) so the same person isn't enrolled twice under different names.
> 3. **Visitors Management (`visitors_screen.dart`):** Unknown strangers detected on camera are automatically logged here as **`Visitor #N`** with a 24-hour pass. Admins can also manually register a guest (`create_visitor_dialog.dart`), extend their pass (`extend_visitor_dialog.dart`), or revoke access (`revoke_visitor_dialog.dart`).
> 4. **Recognition Models (`model_management_screen.dart`):** After adding new people, retrain the model, inspect version history (`model_v1 / v2 / v3`), and roll back with 1 tap (`model_rollback_dialog.dart`) if needed."

---

## SLIDE 14 — APK Walkthrough (Part 4): Data Security & System Settings

**OPEN:** Menu → **System Settings** (`settings_screen.dart`)

**SAY THIS OUT LOUD:**
> "Data security and privacy are built right into **System Settings**:
> - **Snapshot Encryption Toggle:** Encrypts biometric snapshot images on disk so unauthorized users cannot open raw face photos.
> - **Automated Data Retention:** Choose **7, 30, or 90 days** auto-cleanup to delete old unprotected events and orphaned snapshots while keeping enrolled biometric templates safe.
> - **Database Maintenance & Audit Logs:** 1-tap **Optimize Database (VACUUM)**, **Online Database Backup**, **System Health Diagnostics**, and immutable **Audit Logs** tracking every admin action.
> - **Password & PIN Protection:** Change password (`change_password_dialog.dart`) and require Admin password verification for sensitive actions.
> - **8 Individual Scoped Admin Deletion Controls (`clear_all_data_dialog.dart`):** Instead of only an all-or-nothing wipe, Admins can selectively clear **Events, Alerts, Snapshots, Recordings, Enrolled People, Face Samples, Visitors, or Zones** (plus Full Reset) by typing a confirmation phrase + Admin password."

---

## SLIDE 15 — Live Demo Flow, Honest Limitation & Top Faculty Q&A

### 5-Minute Live Demo Order
1. **Notebook (`LK\SafeWatch_Face_Detection_Recognition_Pipeline.ipynb`):** Show dataset counts (91 + 25), YuNet 100% vs Haar 93.8%, and Model 4's 100% Closed / 98.11% Open / 0.00% FAR table.
2. **Start Laptop Server:** Run `python run_flask.py` (or `START_SAFEWATCH.bat`) → open `http://127.0.0.1:8000/login` → click **Start Live** → show enrolled face recognition & unknown Visitor alert.
3. **Show APK Build:** Run `python generate_apk_file.py --dry-run` (or full build) → show `release_apk\SafeWatch_v3.2_Offline_Standalone.apk`.
4. **Offline Phone Demo:** Turn on **Airplane Mode** on Android → open SafeWatch APK → show live on-device face recognition → open the 12-item Menu & **System Settings (Data Security)**.

### Honest Engineering Limitation (Mention This Proactively!)
> *"One known limitation we documented in `SafeWatch_Model_Status_README.md` is that our optional YOLOX-S object detector occasionally mislabels a human as an animal (dog/cat) in person-only scenes. Hard-negative retraining (person-only images with empty animal labels) is currently in progress, and our face recognition & person tracking pipeline is completely unaffected."*

### Quick Answers to Faculty Questions
- **Q: Why Flask instead of Django?**  
  **A:** Flask is lightweight with zero heavy ORM overhead, making it ideal to run alongside a real-time multi-threaded OpenCV/ONNX vision loop offline.
- **Q: Why SQLite instead of MySQL?**  
  **A:** SQLite is a single portable file (`safewatch.db`) requiring no separate database server, and WAL mode supports concurrent reads and writes.
- **Q: How does it know someone is Unknown?**  
  **A:** The 128-D SFace embedding must beat both our calibrated cosine similarity threshold (`0.41`) AND a margin over the second-best match; otherwise the person is marked **Unknown → Visitor #N**.
- **Q: How do you stop alert spam?**  
  **A:** MultiPersonTracker IDs + 5-frame majority voting + configurable cooldown deduplication (30–120 seconds) + 1 snapshot per unknown person.
