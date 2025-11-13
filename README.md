# Scene Graph Generation – Computer Vision Project

This project performs **Scene Graph Generation (SGG)** on images by detecting objects and predicting relationships (e.g., *man riding horse*, *cup on table*).  
It uses a pre-trained model and runs inference directly on sample images.

---

## 🚀 Features
- Extracts **objects**, **predicates**, and **relations** from images  
- Generates **subject–predicate–object** triplets  
- Simple CPU-friendly setup  
- Lightweight inference script for quick testing  

---

## 🛠️ Installation

It is recommended to use a Python virtual environment.

### 1. Create & Activate Virtual Environment
```bash
python3 -m venv venv
source venv/bin/activate     # Linux / macOS
venv\Scripts\activate        # Windows
```

### 2. Install Dependencies
```bash
pip install pillow matplotlib gdown
pip install torch torchvision --extra-index-url https://download.pytorch.org/whl/cpu
pip install scipy
```

### 3. Testing 
```bash
python3 run_inference.py
```