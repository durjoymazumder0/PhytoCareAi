# PhytoCoreAi

### AI-Powered Sapling Identification, Growth Assessment & Disease Diagnosis

&#x20;PhytoCoreAi is a browser-based intelligent plant analysis platform that uses Artificial Intelligence, Computer Vision, and Deep Learning to identify plant species, assess age-based growth conditions, analyze visible plant health, and detect potential diseases.

## 🎯 Project Overview

The platform allows users to upload an image of a sapling and enter its age. The AI system processes the image and evaluates the sapling using species identification, growth assessment, health analysis, and disease detection modules.

The system then generates an understandable diagnostic report with relevant plant-care and disease-management suggestions.

## ❗ Problem Statement

Sapling identification, growth monitoring, and disease diagnosis can require specialized agricultural knowledge. Manual inspection may be time-consuming, and early symptoms can be difficult for inexperienced growers to recognize.

There is a need for an accessible system that combines sapling identification, growth assessment, and preliminary disease analysis in one platform.

## 💡 Proposed Solution

# PhytoCoreAi provides an integrated platform with the following functionalities:

- **Sapling Identification:** Recognizes sapling species from uploaded images.
- **Growth Assessment:** Evaluates visible development against species- and age-specific reference data.
- **Health Assessment:** Identifies visible signs of plant stress or abnormalities.
- **Disease Detection:** Predicts possible plant diseases from image features.
- **Smart Recommendations:** Provides relevant sapling-care and disease-management suggestions using verified reference information.

## ⚙️ Project Workflow

1. User uploads a sapling image.
2. User enters the sapling's age.
3. Backend receives the image and age through an API.
4. Image preprocessing prepares the image for AI inference.
5. Plant identification model predicts the sapling species.
6. Growth and health assessment modules analyze the sapling .
7. Disease detection model evaluates suspicious symptoms.
8. Recommendation engine retrieves relevant care information.
9. System generates a diagnostic report.

## 🧠 AI Model Architecture

| Module                 | Proposed Approach                                 |
| ---------------------- | ------------------------------------------------- |
| sapling Identification | EfficientNet / MobileNet                          |
| Growth Assessment      | Image features + Random Forest / XGBoost          |
| Health Assessment      | Deep Learning classification                      |
| Disease Detection      | EfficientNet / YOLO                               |
| Image Processing       | OpenCV / Pillow                                   |
| Recommendation Engine  | Verified knowledge base; optional LLM integration |

## 🛠️ Technology Stack

**Frontend**

- React.js
- Tailwind CSS

**Backend**

- Python
- FastAPI

**Artificial Intelligence**

- PyTorch
- EfficientNet
- MobileNet
- YOLO
- Scikit-learn

**Image Processing**

- OpenCV
- Pillow
- NumPy

**Database**

- PostgreSQL (planned)

**Deployment**

- Docker (planned)

## 📂 Project Structure

```text
AgriVision-AI/
├── frontend/
├── backend/
├── ai_models/
├── datasets/
├── knowledge_base/
├── docs/
├── .github/
├── README.md
├── LICENSE
├── .gitignore
├── requirements.txt
└── .env.example
```

## 📊 Dataset Sources

Potential research datasets include:

- PlantVillage – plant disease image classification.
- PlantDoc – Plant disease images in natural environments.
- Pl\@ntNet – Plant species identification.
- Locally collected and expert-verified images – Growth assessment and additional validation.

Dataset licenses, attribution requirements, and permitted uses will be checked before redistribution or inclusion.

## 🔌 External APIs & AI Tools

| Tool / Service         | Purpose                           | Status         |
| ---------------------- | --------------------------------- | -------------- |
| PyTorch                | Deep learning framework           | Planned        |
| OpenCV                 | Image processing                  | Planned        |
| FastAPI                | Backend API                       | Planned        |
| EfficientNet           | Image classification architecture | Planned        |
| YOLO / Ultralytics     | Visual detection                  | Planned        |
| External Vision AI API | Optional image analysis           | Not integrated |
| External LLM API       | Optional explanation generation   | Not integrated |

No external AI API is currently required by the proposed initial architecture. This table will be updated to reflect the tools actually used in the implementation.

## 🚀 Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/durjoymazumder0/phytocoreai.git
cd phytocoreai
```

### 2. Create a Python environment

```bash
python -m venv .venv
```

Activate the environment and install dependencies:

```bash
pip install -r requirements.txt
```

### 3. Configure environment variables

```bash
cp .env.example .env
```

### 4. Start the backend

```bash
uvicorn backend.app.main:app --reload
```

### 5. Start the frontend

Once the React application is initialized:

```bash
cd frontend
npm install
npm run dev
```

## 📌 Expected Outcomes

- Automated sapling species identification.
- Preliminary age-based growth assessment.
- Visible sapling health analysis.
- Potential sapling disease detection.
- Intelligent sapling -care recommendations.
- A unified and accessible browser-based platform.

## 🔮 Future Scope

- Mobile application development.
- IoT-based environmental monitoring.
- Long-term sapling growth tracking.
- Support for additional sapling species.
- Multilingual diagnostic reports.
- Advanced agricultural monitoring.

## ⚠️ Disclaimer

AI predictions are intended for preliminary sapling assessment and educational support. Image-based disease predictions are not confirmed laboratory diagnoses. Users should consult qualified agricultural professionals when necessary.

## 👥 Team

- Project Name: PhytoCoreAi
- Competition: Aethermind
- Team Name: Team SADS
- Team Members:&#x20;



1. MD. Shahed Hossain NIshad

2. Abantika nath
3. Durjoy Mazumder
4. MD. Rakibul Islam Siam

## 📄 License

This project is licensed under the MIT License. See the `LICENSE` file for details.

---

**PhytocoreAi— See the&#x20;**&#x73;apling **. Understand Its Growth. Protect Its Health.**

