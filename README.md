# Face Detection and Recognition with YOLOv8 and FaceNet-PyTorch

This project combines YOLOv8 face-keypoint detection with FaceNet-PyTorch embeddings to recognize people from a webcam feed. The notebook builds a face database from local images, detects faces in real time, extracts embeddings, and compares them with cosine similarity. A second pipeline adds ID-based buffering to stabilize recognition across consecutive frames.

## What Is Included

- `facedetect.ipynb` with the full end-to-end pipeline.
- `yolov8n-face-keypoints.pt` for face detection and tracking.
- A bundled `facenet-pytorch/` copy for local FaceNet support.
- `database/` for reference images of known people.
- `result-videos/` for output demos and saved results.

## Model Information

### Face Detector

- Model: YOLOv8 face-keypoint model
- Weights: `yolov8n-face-keypoints.pt`
- Purpose: detect faces and provide bounding boxes/keypoints for each face in the frame
- Runtime: moved to CUDA when available, otherwise CPU

### Face Recognizer

- Model: `InceptionResnetV1`
- Pretrained weights: `vggface2`
- Input size: `160 x 160`
- Output: normalized face embedding vectors
- Matching method: cosine similarity between the live face embedding and database embeddings

### Preprocessing

- Database images are read from `database/`
- Images are resized to `160 x 160`
- Images are converted to tensors and normalized with mean/std of `0.5`
- Each embedding is normalized before being stored in the database tensor

### Recognition Logic

- If the best cosine similarity is at least `0.6`, the matched person name is used
- Otherwise the face is labeled `Unknown`
- The buffered pipeline stores recent labels per tracked face ID and uses majority voting over the last `5` labels

## Setup

### Requirements

- Python 3.8 or newer
- PyTorch
- torchvision
- ultralytics
- facenet-pytorch
- opencv-python
- numpy
- pillow
- Jupyter Notebook or VS Code with the Jupyter extension

### Recommended Environment

If you are running this locally on macOS, create and activate a virtual environment from the project root:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

Install the dependencies:

```bash
pip install torch torchvision ultralytics facenet-pytorch opencv-python numpy pillow jupyter ipykernel
```

If VS Code does not show the environment as a notebook kernel, register it:

```bash
.venv/bin/python -m ipykernel install --user --name face-recog --display-name "Python (.venv)"
```

## How To Run

1. Open `facedetect.ipynb` in VS Code or Jupyter.
2. Select the `.venv` kernel if you created one.
3. Run the notebook cells in order.
4. Make sure `database/` contains images named after the person they belong to, for example `person_1.jpg`.
5. Start the webcam pipeline cell.
6. Press `q` in the OpenCV window to stop the webcam.

## Notebook Workflow

### 1. Load Libraries

The notebook imports PyTorch, torchvision transforms, OpenCV, PIL, NumPy, the YOLO model, and FaceNet-PyTorch.

### 2. Load Models

The notebook creates the device with:

```python
device = torch.device('cuda:0' if torch.cuda.is_available() else 'cpu')
```

It then loads:

```python
face_detector = YOLO('yolov8n-face-keypoints.pt')
face_recognizer = InceptionResnetV1(pretrained='vggface2').eval().to(device)
```

### 3. Build the Face Database

Each image in `database/` is converted into a normalized embedding and stored in a tensor named `Data_Base`. The notebook also extracts a readable person name from the file name.

### 4. Run Live Recognition

For each webcam frame, the notebook:

- Detects faces with YOLOv8
- Crops each detected face
- Generates a FaceNet embedding
- Computes cosine similarity against the database
- Draws the label and bounding box on the frame

### 5. Run Buffered Recognition

The second webcam pipeline keeps a short label history per face ID using `deque(maxlen=5)`. Once the buffer fills, the most common label is shown to reduce frame-to-frame flicker.

## Project Layout

```text
.
├── facedetect.ipynb
├── README.md
├── yolov8n-face-keypoints.pt
├── database/
├── facenet-pytorch/
└── result-videos/
```

## Notes

- The notebook uses OpenCV webcam capture, so macOS camera permission may be required the first time you run it.
- The YOLO detection confidence threshold in the notebook is `0.6`.
- The similarity threshold in the notebook is also `0.6`.
- The buffered version uses `buffer_size = 5`.

## Acknowledgments

- [Ultralytics YOLOv8](https://github.com/ultralytics/ultralytics)
- [FaceNet-PyTorch](https://github.com/timesler/facenet-pytorch)
