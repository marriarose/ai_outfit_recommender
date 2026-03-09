# SmartWardrobe – AI Outfit Recommendation System

SmartWardrobe is a full-stack AI-powered digital closet application. It allows users to upload clothing images, automatically classifies the item and extracts its colors, stores it in a digital wardrobe, and generates outfit recommendations based on color harmony and clothing types.

## Architecture Diagram

```mermaid
graph TD
    Client[React + Tailwind Frontend] -->|API Calls / JSON| API[FastAPI Backend]
    
    subgraph Data & Metadata Storage
        API -->|SQLAlchemy| DB[(PostgreSQL)]
        API -->|File Storage| LocalDisk[Local Uploads Dir]
    end

    subgraph AI/ML Engine
        API -->|Clothing Image| Model[PyTorch ResNet50 Classifier]
        Model -->|Clothing Type/Confidence| API
        API -->|Image Array| KMeans[Scikit-Learn KMeans]
        KMeans -->|Top 3 Dominant Hex Colors| API
    end
```

## AI Pipeline Diagram

```mermaid
sequenceDiagram
    participant User
    participant Model
    participant Metrics
    
    User->>Model: Downloads DeepFashion Dataset
    Note over Model: Transforms & Resizes Image List
    Note over Model: Loads Pretrained ResNet-50
    Model->>Model: Modifies FC layer to 7 classes
    
    loop Per Epoch (Train/Val)
        Model->>Metrics: Computes Loss via CrossEntropy
        Model->>Metrics: Outputs Arrays per Target Map
        Metrics-->>Model: Accuracy %
        Metrics-->>Model: F1-Score Weighted
    end
    
    Model->>User: Saves Fine-tuned model weights
```


## Features
- **User Authentication**: Secure JWT-based Login and Signup.
- **Clothing Upload**: Upload clothing item images (supports drag & drop).
- **AI Classification**: Pretrained ResNet50 CNN automatically classifies the item (e.g. shirt, pants, skirt).
- **Color Extraction**: Scikit-Learn KMeans models extracts dominant colors.
- **Wardrobe Visualization**: Display saved items with dynamically assigned style and season metadata.
- **Outfit Recommendation Engine**: Generates customized outfits suggesting complementary tops, bottoms, and jackets with matching colors.
- **Explainable AI**: Gives reasoning for the suggested outfit.

## Instructions to Run Locally (Docker)

Ensure Docker and Docker Compose are installed on your machine.

1. Clone or navigate to the project root directory.
2. Build and spin up the services using Docker Compose:
   ```bash
   docker-compose up --build
   ```
3. The following services will be available:
   - **Frontend**: http://localhost:3000
   - **Backend API**: http://localhost:8000
   - **Database**: PostgreSQL on port 5432

## Development Guide (Without Docker)

### Frontend (React + Vite)
1. Navigate to the `frontend` folder:
   ```bash
   cd frontend
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Run the development server:
   ```bash
   npm run dev
   ```

### Backend (FastAPI + Python)
1. Navigate to the `backend` folder and set up a virtual environment:
   ```bash
   python -m venv venv
   source venv/bin/activate  # Or venv\Scripts\activate on Windows
   ```
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Start the FastAPI server (Default uses SQLite for local dev if DATABASE_URL is not set):
   ```bash
   uvicorn backend.main:app --reload
   ```

## Instructions to Train ML Pipeline

To fine-tune the classifier specifically for our 7 wardrobe classes, we leverage the **DeepFashion Category and Attribute Prediction Benchmark**.

1. Download the benchmark dataset from the official deep fashion dataset source.
2. Unzip it directly inside the `ml` folder as `DeepFashion`. It must maintain this native structure:
```
ml/
└── DeepFashion/
    ├── Anno/
    │   ├── list_category_cloth.txt
    │   └── list_category_img.txt
    ├── Eval/
    │   └── list_eval_partition.txt
    └── Img/
        └── img/
            └── ... (clothing images)
```

3. Our custom `DeepFashionDataset` class dynamically maps their native 50+ taxonomies into our targeted 7 items (`shirt`, `t-shirt`, `pants`, `skirt`, `jacket`, `dress`, `shorts`).
4. Execute the PyTorch ML training script:
```bash
cd ml
python train.py
```

The script fine-tunes the Pretrained ResNet-50 PyTorch model reporting exact `CrossEntropyLoss`, `AccuracyScore`, and weighted `F1-Score` per iteration. The resulting weights will securely overwrite at `ml/saved_models/wardrobe_model.pth`.
