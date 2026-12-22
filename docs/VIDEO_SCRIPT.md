# Demo video: OCR Data Scanning Tool — narration script with timestamps

Target length 9 to 10 minutes · 1080p · about 130 spoken words per minute · record scene by scene

Legend: **SHOW** = what is on screen and what you click · **SAY** = narration, written to be read aloud.
Pause for a second after every full stop.

Before recording: Docker Desktop running → `docker start ocr-mysql`; `.env` with your MySQL credentials;
terminal font 16 pt; browser/editor zoom 125 %; Do Not Disturb on; on the desk: one printed page of
clear text, one page with small or faint text, and something to cover the camera lens.

---

## 0:00 – 0:20 · Title

**SHOW** Title card: "OCR Data Scanning Tool · Real-time text recognition with EasyOCR, OpenCV and MySQL", your name, course, year. Hold 5 seconds, cut to the application window.

**SAY** "Hello, I'm Sunny Gupta. This is my project, the OCR Data Scanning Tool: a desktop application that reads printed text from a webcam in real time, lets you capture it on demand, and stores every result in a database. In the next ten minutes I'll demo it, then show how it works inside."

## 0:20 – 0:50 · The problem and the goal

**SHOW** A printed page under the webcam, then a glimpse of a spreadsheet being typed by hand (or just the page).

**SAY** "Printed text is everywhere: labels, receipts, documents, forms. Getting it into a computer usually still means typing. The goal was a tool that watches a camera, recognises text as it appears, and with one key press saves the text, its confidence, a timestamp and an annotated image, so the data is searchable later. It had to run on an ordinary laptop with no GPU, and it had to keep working when the database is down."

## 0:50 – 1:40 · First look at the application

**SHOW** Terminal: `python main.py`. The window opens. Move the cursor slowly over each area as you name it: the video canvas with "Camera Off", the control panel, the progress bar and status line, the console. Hover the camera-index spinbox, the confidence slider, and the two toggles.

**SAY** "The application is Python with Tkinter. On the left is the live video canvas. On the right are the controls: Launch Camera, Scan, Stop, Clear Screen, History, Stats, Export and Quit, with shortcuts L, S, Escape and Q. Under them are the settings: which camera to use, the confidence threshold, a preprocessing toggle, and a live-OCR toggle. Below the video is the progress bar, and a status line with frames per second, how many pieces of text are detected, the last confidence, the camera, and which database is connected. The console logs everything with a level: info, OK, warning or error. The first lines show the MySQL connection and the OCR models loading. The button states follow the app state: Scan is disabled until the camera is running."

## 1:40 – 2:40 · Live recognition and the OCR engine

**SHOW** Press **L**. Point the camera at the clear printed page. Green boxes with `text (0.93)` labels appear. Move the page; the boxes follow. Point at the status line as FPS and the detection count update. Slide the confidence threshold up to 0.8 and watch weak boxes disappear, then back to 0.4.

**SAY** "Press L and the camera starts. Every tenth frame is sent to EasyOCR. EasyOCR is two neural networks working together: CRAFT, a text detector that finds where characters are and gives us these boxes, and a CRNN recogniser that reads the characters inside each box. Each label shows the recognised string and a confidence between zero and one. The slider sets the threshold; anything below it is hidden. It runs on the CPU, because a requirement was that it must work on any laptop. The frame rate stays smooth because recognition never runs on the user-interface thread, which I'll come back to."

## 2:40 – 3:50 · A scan, step by step

**SHOW** Press **S**. The progress bar walks through: Capturing frame → Preprocessing → Running OCR → Saving image → Writing to DB → Done. The console prints each step, then one `[OK] Detected '...' (confidence 0.xx)` line per string, the saved image path, and `Stored N detection(s) in MySQL`. The beep plays. Open `captures/` in Finder and show the annotated PNG. Untick *Preprocess before scan*, scan again, and compare the console output.

**SAY** "Scan freezes the current frame and runs the full pipeline, shown as six steps. Preprocessing converts the frame to grayscale, removes sensor noise with non-local-means denoising, and improves contrast with CLAHE, contrast-limited adaptive histogram equalisation, which helps a lot with uneven lighting. Then OCR runs on the whole frame at full accuracy. The frame is drawn with its boxes and saved as a PNG, and one row per recognised string goes to MySQL: the text, the confidence, the four corners of its box, the image path, the language and the timestamp. A beep confirms it. Preprocessing is a toggle, so I can compare both results on the same page; on a clean page the difference is small, on a faint page it is not."

## 3:50 – 4:40 · History, statistics and export

**SHOW** Click **History**: the table of scans. Type a word in Search and press Enter; select a row and click Open Image; click Export with JSON selected; close the window. Click **Stats**: scans per day and the confidence histogram. Click **Export** in the main window, save a CSV, open it in a text editor or spreadsheet.

**SAY** "History lists every stored string with its time, confidence and image. Search is a case-insensitive substring match, rows can be deleted, and the visible rows can be exported. Stats is matplotlib embedded in Tkinter: how many scans per day, and the distribution of confidence, which is a quick way to see whether the lighting and camera setup are good. The Export button writes everything as CSV, JSON or plain text, with the same columns as the database."

## 4:40 – 5:30 · The database and offline mode

**SHOW** Open `database/schema.sql` in the editor. Then the terminal with a query: `SELECT id, detected_text, ROUND(confidence,2), created_at FROM scans ORDER BY id DESC LIMIT 5;`. Then stop MySQL (`docker stop ocr-mysql`), restart the app, and point at the console line `[WARN] MySQL unavailable ... Running in OFFLINE mode`; do a scan; show History still works. Start MySQL again.

**SAY** "The schema has two tables. scan_sessions records each camera session with start and end time. scans holds one row per recognised string, linked to its session by a foreign key, with an index on the timestamp and a full-text index on the text. Every query is parameterised, credentials come only from a dot-env file, and the database and tables are created on first run. Now the important part: if MySQL is unreachable, the tool does not crash. It switches to a local SQLite file, prints a clear warning, and every feature keeps working. Scans made offline are still searchable and exportable."

## 5:30 – 6:20 · Robustness: what happens when things go wrong

**SHOW** With the camera running, cover the lens and press **S**: console shows `[WARN] Frame is blank - is the lens covered or the room too dark?`. Point the camera at a blank wall and press **S**: `[WARN] No text detected`. Press **S** while the camera is off: `[WARN] Launch the camera before scanning.` Open `logs/app.log` and scroll.

**SAY** "Error handling was a requirement, not an afterthought. A covered lens or a dark room is detected before OCR runs and reported as a blank frame. A wall with no text gives a clear message and stores nothing. If the camera disconnects mid-stream, the capture thread retries three times and then tells the user. If the OCR models cannot be downloaded on the first run, the message says to check the internet connection. Every exception is written to a rotating log file with its traceback, and the user only ever sees one plain sentence, never a stack trace."

## 6:20 – 7:20 · Architecture and threading

**SHOW** `README.md` → the Architecture section with the component tree and the threading paragraph. Then open `core/camera.py` (the capture loop), `core/ocr_worker.py` (submit_live dropping frames when busy), and `gui/app.py` (`_post` and `_pump`). Zoom in on each for a few seconds.

**SAY** "The code is split into layers. core holds the hardware and inference parts: the camera manager, the OCR engine, the worker thread, the preprocessing and drawing functions, and the scan pipeline, with no Tkinter in them at all. database has a repository interface with a MySQL implementation and a SQLite one behind a manager that picks the right backend. gui has the panels and the main window. Three threads cooperate. The camera thread reads frames into a two-slot queue where the newest frame wins, so memory cannot grow. One OCR worker thread runs all inference, live preview and scans alike; if a live frame arrives while it is busy, the frame is dropped instead of queued, which is why the preview never lags behind reality. The Tk main thread is the only one that touches widgets: background threads post small callbacks into a queue, and a timer on the main thread drains it every thirty milliseconds. Quitting joins every thread, releases the camera and closes the database before the window is destroyed."

## 7:20 – 8:00 · Configuration and project layout

**SHOW** `.env.example` in the editor, then `config/settings.py` briefly (the validation helpers), then the folder tree in the editor sidebar.

**SAY** "Everything configurable is in one dot-env file: database credentials, camera index and resolution, OCR languages, GPU auto-detection, how often live OCR runs, the default confidence threshold, preprocessing, audio and log level. Values are validated with safe defaults, so a typo like a negative camera index does not crash the app, it falls back and tells you. EasyOCR runs on CUDA automatically if PyTorch finds it, otherwise on CPU. Adding a language is one setting; EasyOCR downloads the extra model."

## 8:00 – 8:50 · Testing and verification

**SHOW** Terminal: `pytest -q tests/test_camera.py tests/test_detector.py tests/test_ocr_engine.py tests/test_db_manager.py tests/test_scan_pipeline.py tests/test_app_smoke.py tests/test_helpers.py tests/test_settings.py tests/test_gui_panels.py` → all passed. Open `tests/test_camera.py` and show the `FakeCapture` class; open `tests/test_app_smoke.py` and show the headless scan test.

**SAY** "The tool was built test-first, and the tests need no hardware. The camera manager is tested with a fake video capture that can fail on demand, which proves the reconnect logic. The preprocessing functions are checked for shapes and types. The database layer runs against SQLite always and against real MySQL when it is available, and the error messages for wrong credentials or a stopped server are tested with a mocked connector. The OCR engine is tested on an image I generate with Pillow containing known text, and it has to read that text back. Finally a headless smoke test boots the whole application with a synthetic camera, performs a scan, and asserts a database row was written and no thread was left running. Lint and compile checks run as well."

## 8:50 – 9:20 · Notebook walkthrough (optional scene)

**SHOW** Open `notebooks/demo.ipynb` in VS Code and scroll: sample image, raw `readtext` output, OpenCV boxes, confidence thresholds, saving through the repository.

**SAY** "For anyone learning EasyOCR, the repository includes a notebook that walks through the same pipeline on a generated image: the raw output of readtext, which is a box, a string and a confidence for every detection, drawing the boxes with OpenCV, what different thresholds keep, and storing results through the same repository layer the app uses."

## 9:20 – 9:45 · Limitations and close

**SHOW** README troubleshooting table, then the title card.

**SAY** "Limitations: recognition is for printed text, accuracy drops on handwriting, curved surfaces and poor light, and CPU inference takes one to two seconds per scan at 720p. Next steps would be barcode support and a GPU build for higher throughput. [Optional, one sentence: The same engine is already the foundation of a second application I built for reading prescriptions.] The source, tests, documentation and the notebook are in the repository. Thank you for watching."

---

## Cue sheet

| Time | Keys / clicks |
|---|---|
| 0:50 | `python main.py` |
| 1:40 | **L**; point camera at printed page; slider to 0.8 and back |
| 2:40 | **S**; open `captures/`; untick Preprocess; **S** |
| 3:50 | History → Search → Open Image → Export JSON; Stats; Export CSV |
| 4:40 | `schema.sql`; SQL query; `docker stop ocr-mysql`; restart app; scan; `docker start ocr-mysql` |
| 5:30 | cover lens + **S**; blank wall + **S**; **Esc** then **S**; open `logs/app.log` |
| 6:20 | README Architecture; `core/camera.py`, `core/ocr_worker.py`, `gui/app.py` |
| 7:20 | `.env.example`; `config/settings.py`; folder tree |
| 8:00 | pytest command; `tests/test_camera.py`; `tests/test_app_smoke.py` |
| 8:50 | `notebooks/demo.ipynb` |
| 9:20 | README troubleshooting; title card; **Q** |

## Editing notes

- Keep each scene a separate take; iMovie joins them.
- Captions worth adding: 1:40 "EasyOCR = CRAFT detector + CRNN recogniser", 2:40 "grayscale → denoise → CLAHE", 6:20 "camera thread → queue → OCR worker → Tk main thread".
- If MySQL takes more than a few seconds to stop or start, cut the wait.
- Total narration is about 1,500 words, roughly 9.5 minutes at a calm pace.
