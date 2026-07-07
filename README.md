# FLFSS — Face Lock Folder Security System

A Python desktop application that uses **face recognition** to control access to folders on Windows. Only registered users can create, lock, or unlock folders — all actions are logged automatically.

---

## Features

- **Face Registration** — Capture and store face data for users (name, department, roll number)
- **Face-Authenticated Folder Control** — Create, lock, and unlock desktop folders using live face verification
- **Folder Hiding** — Locked folders are hidden using Windows `attrib` command
- **Action Logging** — Every action is logged to both CSV and Excel files with timestamps
- **Tkinter GUI** — Simple tabbed interface for registration and folder management

---

## Project Structure

```
FLFSS project/
├── main.py                  # GUI entry point (Tkinter)
├── register_face.py         # Face registration logic
├── face_recognition_lock.py # Folder create/lock/unlock with face auth
├── utils/
│   ├── camera_utils.py      # Camera capture helper
│   ├── face_utils.py        # Face scanning and matching
│   ├── folder_utils.py      # Folder hide/unhide on Desktop
│   └── logger.py            # CSV and Excel action logger
├── data_set/                # Stores registered face images
└── logs/
    ├── actions.csv
    └── actions.xlsx
```

---

## Requirements

- Python 3.8+
- Windows OS (folder hiding uses `attrib` command)

### Install Dependencies

```bash
pip install opencv-python face_recognition openpyxl
```

> `face_recognition` requires `dlib`. On Windows, it's easiest to install via:
> ```bash
> pip install cmake
> pip install dlib
> pip install face_recognition
> ```

---

## Usage

```bash
python main.py
```

### Register Tab
1. Enter your **Name**, **Department**, and **Roll Number**
2. Click **Register Face**
3. A camera window opens — press **Space** 5 times to capture face samples

### Face Lock Folder Tab
1. Enter a **Folder Name**
2. Use **Create Folder**, **Lock Folder**, or **Unlock Folder**
3. Each action triggers live face verification via webcam
4. On successful match, the action is performed and logged

---

## Configuration

The default folder path is set to the Desktop in `utils/folder_utils.py`:

```python
BASE_PATH = r"C:\Users\<your-username>\OneDrive\Desktop"
```

Update this path to match your system before running.

---

## Logs

All actions (register, create, lock, unlock) are saved to:
- `logs/actions.csv`
- `logs/actions.xlsx`

Each log entry contains: Name, Department, Roll Number, Action, Timestamp.

---

## How It Works

1. Face images are stored in `data_set/<name>_<dept>_<roll>/`
2. On any folder action, the webcam scans for a face and compares it against all registered encodings using a tolerance of `0.45`
3. If a match is found, the action proceeds; otherwise it is denied
4. Folders are hidden/unhidden using the Windows `attrib` command

---

## License

MIT License
