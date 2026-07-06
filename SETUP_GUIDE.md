# Project Setup Guide

This document lists the full setup steps for running the project on macOS, Windows, and Linux.

## 1. Prerequisites

Install these tools before starting:

- Git
- Python 3.8 or newer
- pip
- VS Code or Jupyter Notebook
- A webcam for live recognition

If Python is not installed, install it first:

- macOS: install from https://www.python.org/downloads/ or use Homebrew
- Windows: install from https://www.python.org/downloads/
- Linux: install using your package manager

## 2. Clone the Repository

Open a terminal and clone the project:

```bash
git clone https://github.com/erfan-mtzv/Face-Detection-and-Recognition-with-YOLOv8-and-FaceNet-PyTorch.git
cd Face-Detection-and-Recognition-with-YOLOv8-and-FaceNet-PyTorch
```

## 3. Create a Virtual Environment

Use one virtual environment for the project and keep all packages inside it.

### macOS / Linux

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### Windows PowerShell

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
```

### Windows Command Prompt

```cmd
py -m venv .venv
.venv\Scripts\activate.bat
```

If your system uses `python` instead of `python3`, you can use:

```bash
python -m venv .venv
```

## 4. Upgrade pip

After activating the environment, upgrade pip:

```bash
python -m pip install --upgrade pip
```

## 5. Install Required Packages

Install the main runtime and notebook dependencies:

```bash
pip install ultralytics opencv-python notebook pandas numpy matplotlib
```

The notebook also uses PyTorch and FaceNet-PyTorch. Install them as well if they are not already present:

```bash
pip install torch torchvision facenet-pytorch pillow jupyter ipykernel
```

## 6. Clone FaceNet-PyTorch

If the `facenet-pytorch/` folder is not already included in the project, clone it into the repository root:

```bash
git clone https://github.com/timesler/facenet-pytorch.git
```

If the folder already exists, skip this step.

## 7. Verify the Folder Structure

After setup, the repository should contain these important items:

```text
facedetect.ipynb
database/
yolov8n-face-keypoints.pt
facenet-pytorch/
```

## 8. Register the Virtual Environment in Jupyter

This step helps VS Code and Jupyter detect the environment as a notebook kernel.

```bash
.venv/bin/python -m ipykernel install --user --name face-recog --display-name "Python (.venv)"
```

On Windows, use:

```powershell
.\.venv\Scripts\python.exe -m ipykernel install --user --name face-recog --display-name "Python (.venv)"
```

## 9. Open the Notebook

Open `facedetect.ipynb` in VS Code or Jupyter Notebook and select the `.venv` kernel.

## 10. Run the Notebook Cells

Run the cells in order. The notebook will:

1. Load the libraries
2. Load the YOLOv8 face detector
3. Load the FaceNet model
4. Build the face database from the `database/` folder
5. Start webcam face detection and recognition

## 11. Prepare the Database Images

Put reference images of known people inside the `database/` folder.

Recommended rules:

- Use clear face images
- Keep one folder or file naming style for each person
- Make sure the names in the images are easy to read in the notebook

## 12. Run Live Recognition

When the webcam pipeline starts:

1. Allow camera access if the operating system asks for permission
2. Let the notebook load the models
3. Point the webcam at a face
4. Press `q` in the OpenCV window to stop the stream

## 13. Platform Notes

### macOS

- The first time you run OpenCV webcam capture, macOS may ask for camera permission.
- If the camera does not open, check System Settings and allow access for Terminal, VS Code, or Python.

### Windows

- Use PowerShell or Command Prompt depending on what is available.
- If PowerShell blocks activation scripts, run:

```powershell
Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
```

### Linux

- Some Linux systems require extra webcam permissions or OpenCV camera packages.
- If the webcam does not open, check whether another app is already using it.

## 14. Common Troubleshooting

### `python` or `python3` is not found

Install Python and make sure it is added to PATH.

### Virtual environment does not activate

Confirm that `.venv` was created in the project root and use the correct activation command for your shell.

### Notebook kernel does not appear

Run the `ipykernel install` command again and reopen VS Code or Jupyter.

### Module import errors

Reinstall the missing package inside the active virtual environment with `pip install <package-name>`.

### Webcam does not work

Check camera permissions, close other apps using the camera, and confirm that the notebook is running on the correct Python environment.

## 15. Quick Setup Summary

### macOS / Linux

```bash
git clone https://github.com/erfan-mtzv/Face-Detection-and-Recognition-with-YOLOv8-and-FaceNet-PyTorch.git
cd Face-Detection-and-Recognition-with-YOLOv8-and-FaceNet-PyTorch
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
pip install ultralytics opencv-python notebook pandas numpy matplotlib torch torchvision facenet-pytorch pillow jupyter ipykernel
git clone https://github.com/timesler/facenet-pytorch.git
```

### Windows PowerShell

```powershell
git clone https://github.com/erfan-mtzv/Face-Detection-and-Recognition-with-YOLOv8-and-FaceNet-PyTorch.git
cd Face-Detection-and-Recognition-with-YOLOv8-and-FaceNet-PyTorch
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install ultralytics opencv-python notebook pandas numpy matplotlib torch torchvision facenet-pytorch pillow jupyter ipykernel
git clone https://github.com/timesler/facenet-pytorch.git
```
