# Face Recognition Attendance System

A desktop application built with Python and Tkinter that automates student attendance tracking using facial recognition. It captures face samples, trains a classifier, and marks attendance in a MySQL database when a known face is detected via webcam.

\---

## Project Structure

```
face\_recognition\_system/
│
├── login.py             # Entry point — login \& registration UI
├── mainpage.py          # Dashboard with navigation cards
├── studentpage.py       # Student CRUD management + photo capture
├── face\_recognition.py  # Live face recognition \& attendance marking
├── train.py             # Train the LBPH face classifier
├── attendance.py        # Attendance viewer, manual entry \& CSV export
│
├── data/                # Stores captured face image samples
├── classifier.xml        # Trained LBPH classifier (generated after training)
│
└── images/              # UI images/icons used by the app
    ├── student icon.webp
    ├── face detection.jpg
    ├── student\_img.png
    ├── train\_data.jpg
    └── exit-icon.jpg
```

\---

## Database Setup

Two MySQL databases are required or you can use one also.

### 1\. `login\_system` — for user authentication

```sql
CREATE DATABASE login\_system;

USE login\_system;

CREATE TABLE users (
    id           INT AUTO\_INCREMENT PRIMARY KEY,
    username     VARCHAR(50) UNIQUE NOT NULL,
    firstname    VARCHAR(50),
    lastname     VARCHAR(50),
    contact      VARCHAR(10),
    email        VARCHAR(100),
    security\_q   VARCHAR(100),
    security\_a   VARCHAR(100),
    password     VARCHAR(64)   -- SHA-256 hash
);
```

### 2\. `face\_recognizer` — for students and attendance

```sql
CREATE DATABASE face\_recognizer;

USE face\_recognizer;

CREATE TABLE student (
    Dep         VARCHAR(50),
    course      VARCHAR(20),
    Year        VARCHAR(20),
    Semester    VARCHAR(20),
    student\_id  INT PRIMARY KEY,
    Name        VARCHAR(100),
    Division    VARCHAR(10),
    Roll        VARCHAR(20),
    Gender      VARCHAR(10),
    Dob         VARCHAR(20),
    Email       VARCHAR(100),
    Phone       VARCHAR(15),
    Address     VARCHAR(200),
    Teacher     VARCHAR(100),
    PhotoSample VARCHAR(10)
);

CREATE TABLE attendance (
    id          INT AUTO\_INCREMENT PRIMARY KEY,
    student\_id  VARCHAR(20),
    roll        VARCHAR(20),
    name        VARCHAR(100),
    department  VARCHAR(50),
    time        VARCHAR(20),
    date        DATE,
    status      VARCHAR(20),
    UNIQUE KEY unique\_attendance (roll, date)
);
```

\---

## Installation

### Prerequisites

* Python 3.8+
* MySQL Server
* Webcam

### Python Dependencies

```bash
pip install opencv-python opencv-contrib-python
pip install Pillow
pip install mysql-connector-python
pip install numpy
```

> \*\*Note:\*\* `opencv-contrib-python` is required for the `cv2.face.LBPHFaceRecognizer` module used in training and recognition.

\---

## Configuration

All database connection details are currently hardcoded. Before running, update the following in each file:

|File|Variable|Default|
|-|-|-|
|`login.py`|`password`|`password12`|
|`studentpage.py`|`password`|`password12`|
|`face\_recognition.py`|`password`|`password12`|
|`attendance.py`|`password`|`password12`|
|`train.py`|*(no DB connection)*|—|

Also update the **absolute image paths** in `studentpage.py` and `face\_recognition.py` (currently pointing to a specific machine's desktop):

```python
# Example — replace with your actual path or use relative paths:
img\_left = Image.open(r"images/student\_img.png")
```

\---

## Running the Application

```bash
python login.py
```

This opens the login screen. You must register an account first before logging in.

\---

## Module Breakdown

### `login.py` — Entry Point

* Full-screen login form with gradient background
* SHA-256 password hashing
* Registration form with validation (email format, 10-digit phone)
* Security question for account recovery
* On successful login, opens the main dashboard

### `mainpage.py` — Dashboard (`Face\_Recognition\_System`)

* Navigation hub with 6 icon cards:

  * **Student Details** → `studentpage.py`
  * **Face Detector** → `face\_recognition.py`
  * **Attendance** → `attendance.py`
  * **Train Data** → `train.py`
  * **Photos** → opens the `data/` folder
  * **Logout** → returns to login screen
* Live clock display in the header

### `studentpage.py` — Student Management (`Student`)

* Add, update, delete, and search student records
* Fields: Department, Course, Year, Semester, Student ID, Name, Division, Roll, Gender, DOB, Email, Phone, Address, Teacher
* **Take Photo Sample**: Captures 100 face images via webcam, saved as `data/user.<student\_id>.<n>.jpg`
* **Update Photo Sample**: Deletes old images and recaptures
* Searchable table (by Name or Roll)

### `train.py` — Classifier Training (`Train`)

* Reads all images from the `data/` folder
* Trains an **LBPH (Local Binary Patterns Histogram)** face recognizer
* Saves the trained model to `classifier.xml`
* Must be run after adding new students' photo samples

### `face\_recognition.py` — Live Recognition (`Face\_Recognition`)

* Loads `classifier.xml` and opens the webcam
* Detects faces using Haar Cascade (`haarcascade\_frontalface\_default.xml`)
* If confidence > 77%, identifies the student and displays their ID, Roll, Name, and Department
* Automatically marks attendance in the `attendance` table (duplicate entries per day are silently ignored)
* Unknown faces are highlighted with a red rectangle

### `attendance.py` — Attendance Management (`Attendance`)

* Displays all attendance records from the database
* Manual attendance entry with duplicate-per-day check
* Export all records to a CSV file (clears the table after export)
* Click a row to populate the form fields for editing

\---

## Typical Workflow

```
1. Register / Login          →  login.py
2. Add a Student             →  Student Details → Save
3. Capture Face Samples      →  Student Details → Take a Photo Sample (100 photos)
4. Train the Classifier      →  Train Data → TRAIN DATA
5. Run Face Recognition      →  Face Detector → Face Recognition
6. View / Export Attendance  →  Attendance
```

\---

\---

## Technologies Used

|Technology|Purpose|
|-|-|
|Python 3|Core language|
|Tkinter|GUI framework|
|OpenCV (`cv2`)|Face detection, capture, recognition|
|Pillow (PIL)|Image handling in UI|
|MySQL|Data persistence|
|`mysql-connector-python`|MySQL connectivity|
|NumPy|Image array processing|
|`hashlib`|SHA-256 password hashing|
|`csv`|Attendance export|

\---

## License

This project is for educational purposes.
