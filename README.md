

````markdown
# 🧠 Custom Object Detection with YOLOv5 and Roboflow (Google Colab)

This repository demonstrates how to train a custom object detection model using **YOLOv5** and a dataset hosted on **Roboflow**.

## 📁 Project Structure

- **Colab Notebook:** Run your training in Google Colab using GPU
- **Dataset Source:** Roboflow-hosted dataset (downloaded directly via API)
- **Framework:** [YOLOv5](https://github.com/ultralytics/yolov5) by Ultralytics
- **Use Case:** Rider helmet detection (with/without helmet)

---

## 🔧 Setup Instructions

### 1. Clone YOLOv5 and install dependencies

```bash
!git clone https://github.com/ultralytics/yolov5
%cd yolov5
!pip install -r requirements.txt
!pip uninstall -y wandb  # optional
````

### 2. Download your dataset from Roboflow

```python
!pip install roboflow

from roboflow import Roboflow
rf = Roboflow(api_key="YOUR_API_KEY")
project = rf.workspace("yolov8-vifmq").project("capstone_rider_helmet_rtms-riqri")
dataset = project.version(1).download("yolov5")
```

> Replace `"YOUR_API_KEY"` with your actual [Roboflow API key](https://app.roboflow.com/settings/api).

---

## 📦 Dataset Structure

Once downloaded, your dataset should follow this structure:

```
capstone_rider_helmet_RTMS-1/
├── train/
│   └── images/, labels/
├── valid/
│   └── images/, labels/
├── test/
│   └── images/, labels/
├── data.yaml
```

Make sure `data.yaml` is properly configured:

```yaml
train: /content/capstone_rider_helmet_RTMS-1/train/images
val: /content/capstone_rider_helmet_RTMS-1/valid/images
test: /content/capstone_rider_helmet_RTMS-1/test/images

nc: 2
names: ['with_helmet', 'without_helmet']
```

---

## 🏋️‍♂️ Train the Model

```bash
!python train.py \
  --img 640 \
  --batch 16 \
  --epochs 50 \
  --data /content/capstone_rider_helmet_RTMS-1/data.yaml \
  --weights yolov5s.pt \
  --name helmet_detector_v1
```

---

## 🧪 Evaluate Results

Visualize results after training:

```python
from IPython.display import Image
Image(filename='runs/train/helmet_detector_v1/results.png', width=1000)
```

---

## 🚀 Run Inference

```bash
!python detect.py \
  --weights runs/train/helmet_detector_v1/weights/best.pt \
  --img 640 \
  --conf 0.35 \
  --source /content/capstone_rider_helmet_RTMS-1/test/images
```

---

## 🧠 Deployment (Optional)

Use `Roboflow.deploy()` to host your trained model on Roboflow’s inference API.

---

## 🤝 Credits

* [Ultralytics YOLOv5](https://github.com/ultralytics/yolov5)
* [Roboflow](https://roboflow.com) for dataset hosting and tools

---

## 📜 License

This project uses YOLOv5 which is licensed under the [MIT License](https://github.com/ultralytics/yolov5/blob/master/LICENSE).

```

---

Would you like this converted into a Colab notebook as well? Or want a YOLOv8 version of this `README.md`?
```
