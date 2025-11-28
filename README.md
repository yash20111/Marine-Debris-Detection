# 🌊 Marine Pollution Detection System

A deep learning-based system for detecting marine pollution using YOLO models with Grad-CAM visualization.

## 🚀 Quick Start

### Installation
```bash
pip install -r requirements.txt
streamlit run App.py
```

### Usage
1. Select a YOLO model (Nano/Small/Medium)
2. Choose input type (Image/Video)
3. Upload file and view results
4. Results are automatically saved to `output/` directory

## 📁 Project Structure

```
├── App.py                    # Main Streamlit application
├── GradCAM_yolo.py          # Grad-CAM implementation
├── requirements.txt          # Python dependencies
├── yolo models/             # Pre-trained YOLO models
│   ├── yolov8_model.pt      # YOLOv8 base (6MB)
│   ├── yolov8small_model.pt # YOLOv8 small (21MB)
│   ├── yolov8m_model.pt     # YOLOv8 medium (50MB)
│   ├── yolov10nano_model.pt # YOLOv10 nano (5.5MB)
│   └── yolov10small_model.pt# YOLOv10 small (16MB)
└── templates/               # Web interface templates
```

## ✨ Features

- **Multi-model Support**: YOLOv8 & YOLOv10 variants
- **Dual Input**: Image (JPG/PNG) & Video (MP4/AVI/MOV) processing
- **Real-time Detection**: Live processing with confidence scores
- **Grad-CAM Visualization**: Explainable AI heatmaps
- **Beautiful UI**: Modern gradient interface
- **GPU Acceleration**: CUDA support for faster processing

## 🤖 Models

| Model | Size | Speed | Use Case |
|-------|------|-------|----------|
| YOLOv8 Nano | 6MB | ⚡⚡⚡ | Real-time |
| YOLOv8 Small | 21MB | ⚡⚡ | Balanced |
| YOLOv8 Medium | 50MB | ⚡ | High accuracy |
| YOLOv10 Nano | 5.5MB | ⚡⚡⚡ | Latest nano |
| YOLOv10 Small | 16MB | ⚡⚡ | Latest small |

## 💻 API Usage

### Basic Detection
```python
from ultralytics import YOLO
model = YOLO('yolo models/yolov8_model.pt')
results = model('image.jpg')
```

### Grad-CAM Analysis
```python
from GradCAM_yolo import yolov8_heatmap
model = yolov8_heatmap(weight='yolo models/yolov8small_model.pt')
model('input.jpg', 'output/')
```

## 🛠️ Requirements

- Python 3.8+
- CUDA GPU (optional)
- 8GB+ RAM

## 📄 Dependencies

- streamlit
- ultralytics
- opencv-python-headless
- pillow
- numpy
- torch

## 🐛 Troubleshooting

- **CUDA Memory**: Use smaller models or CPU
- **Model Loading**: Check file paths in `App.py`
- **Grad-CAM**: Install `pytorch-grad-cam`

## 📞 Support

Create an issue on GitHub for questions or contributions.

---

**🌊 Making marine pollution detection accessible through AI.** 