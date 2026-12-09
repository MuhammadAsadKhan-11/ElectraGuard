# ⚡ ElectraGuard — AI-Powered Electricity Theft Detection System

<div align="center">

![ElectraGuard Banner](https://img.shields.io/badge/ElectraGuard-AI%20Powered-blue?style=for-the-badge&logo=lightning)

[![Python](https://img.shields.io/badge/Python-3.10%2B-blue?style=flat-square&logo=python)]()
[![FastAPI](https://img.shields.io/badge/FastAPI-Backend-009688?style=flat-square&logo=fastapi)]()
[![TensorFlow](https://img.shields.io/badge/TensorFlow-MLP-orange?style=flat-square&logo=tensorflow)]()
[![XGBoost](https://img.shields.io/badge/XGBoost-Ensemble-189AB4?style=flat-square)]()
[![React Native](https://img.shields.io/badge/React%20Native-Expo-61DAFB?style=flat-square&logo=react)]()
[![Render](https://img.shields.io/badge/Deployed%20on-Render-46E3B7?style=flat-square&logo=render)]()
[![Hugging Face](https://img.shields.io/badge/Models-Hugging%20Face%20Hub-FFD21E?style=flat-square&logo=huggingface)]()
[![AWS S3](https://img.shields.io/badge/AWS-S3%20Evidence%20Storage-FF9900?style=flat-square&logo=amazons3)]()
[![Firebase](https://img.shields.io/badge/Firebase-Firestore-FFCA28?style=flat-square&logo=firebase)]()
[![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)]()

**A full-stack, AI-powered mobile application that detects electricity theft, manages evidence securely in the cloud, and answers legal questions through a RAG chatbot built on Pakistani legal sources — in four languages.**

[Features](#-features) • [Screenshots](#-screenshots) • [Architecture](#-system-architecture) • [Tech Stack](#-tech-stack) • [Installation](#-installation) • [API Docs](#-api-documentation) • [Portals](#-portals)

</div>

---

## 📸 Preview

<p align="center">
  <img src="screenshots/screen02.jpeg" width="25%" alt="ElectraGuard Dashboard" />
  <img src="screenshots/screen03.jpeg" width="25%" alt="Real-time Alerts" />
  <img src="screenshots/screen04.jpeg" width="25%" alt="AI Legal Chatbot" />
</p>

---

## 📌 Table of Contents

- [Overview](#-overview)
- [Features](#-features)
- [Screenshots](#-screenshots)
- [System Architecture](#-system-architecture)
- [Tech Stack](#-tech-stack)
- [Project Structure](#-project-structure)
- [Portals](#-portals)
- [AI & Machine Learning](#-ai--machine-learning)
- [RAG Chatbot](#-rag-chatbot)
- [Evidence Management](#-evidence-management)
- [Multi-Language & Theme Support](#-multi-language--theme-support)
- [Authentication & Security](#-authentication--security)
- [Installation](#-installation)
- [Environment Variables](#-environment-variables)
- [API Documentation](#-api-documentation)
- [Deployment](#-deployment)
- [Contributing](#-contributing)
- [Author](#-author)

---

## 🔍 Overview

Electricity theft is a **billion-dollar global problem** affecting utility companies and honest consumers alike. Traditional detection methods are slow, manual, and reactive. **ElectraGuard** flips the script.

ElectraGuard combines three things in one system:

1. **Machine learning** that detects suspicious consumption patterns, trained on real **China grid station data** using an ensemble of MLP, XGBoost, and Soft Voting. Trained models are hosted in a **private Hugging Face repository** and loaded securely by the backend for live predictions.
2. **Evidence management** where consumers and admins can upload and review case evidence, stored securely on **AWS S3** with metadata tracked in **Firebase**.
3. **A RAG-powered legal chatbot** grounded in a knowledge base scraped from Pakistani legal websites, so users get relevant, source-based answers instead of guesses.

The entire backend is built with **FastAPI**, and the mobile app supports **English, Urdu, Roman Urdu, and Arabic**.

> Built as part of the DecodeLabs AI Engineering Industrial Training Kit — Batch 2026 (Final Year Project).

---

## ✨ Features

### 🧠 AI-Powered Theft Detection
- Trained on **China grid station consumption data**
- Three modeling approaches compared: **MLP**, **XGBoost**, and an **Ensemble using Soft Voting**
- Ensemble model achieves **94% accuracy**
- Flags irregular consumption patterns that indicate theft or unauthorized usage

### 🤖 RAG Legal Chatbot
- Knowledge base built by **scraping Pakistani legal websites**
- Knowledge base loaded into memory from JSON when the server starts
- Each user query is converted to an **embedding** and matched against the knowledge base to retrieve the most relevant context
- Answers are generated from retrieved context, giving grounded, relevant responses
- Helps users understand alerts, legal rights, and next steps

### 📂 Evidence Management
- Consumers and admins can **upload evidence** (photos, documents) against a case
- Files stored on **AWS S3**
- **Evidence metadata stored in Firebase Firestore**, so it stays searchable and accessible later
- Both consumers and admins can **view evidence for their cases**

### 🌍 Multi-Language & Theme Settings
- Choose between **English, Urdu, Roman Urdu, and Arabic**
- Switch themes (light/dark) from system settings

### ☁️ Cloud Deployment
- **FastAPI backend deployed on Render**
- **ML models hosted on Hugging Face Hub** (private repository)
- The backend downloads the model using a **private access token**, then runs predictions on the server
- **AWS S3** for evidence files and **Firebase** for metadata

### 👥 Dual Portal System
- **Admin Portal** — oversight, user management, case review, analytics
- **Consumer Portal** — personal dashboard, alerts, evidence, chatbot

### 🔐 Security
- Secure authentication with role-based access control (Admin vs Consumer)
- Password hashing and token-based sessions
- Private S3 bucket with controlled access to evidence files

---

## 📸 Screenshots

### 👤 Consumer Portal

<p align="center">
  <img src="screenshots/screen01.jpeg" width="22%" alt="Login" />
  <img src="screenshots/screen02.jpeg" width="22%" alt="Dashboard" />
  <img src="screenshots/screen03.jpeg" width="22%" alt="Alerts" />
  <img src="screenshots/screen04.jpeg" width="22%" alt="AI Chatbot" />
</p>

### 🔴 Admin Portal

<p align="center">
  <img src="screenshots/screen05.jpeg" width="22%" alt="Admin Dashboard" />
  <img src="screenshots/screen06.jpeg" width="22%" alt="User Management" />
  <img src="screenshots/screen07.jpeg" width="22%" alt="System Analytics" />
</p>

---

## 🏗 System Architecture

```
┌──────────────────────────────────────────────────────────────┐
│                     ELECTRAGUARD SYSTEM                       │
├──────────────────────────────────────────────────────────────┤
│                                                               │
│   📱 React Native (Expo) App — Android & iOS                 │
│        │                                                      │
│        ├──── Consumer Portal                                  │
│        └──── Admin Portal                                     │
│              │   (English | اردو | Roman Urdu | العربية)      │
│              │                                                │
│        ┌─────▼───────────────────────────────┐               │
│        │            FastAPI Backend           │               │
│        │  Auth • Alerts • Evidence • Chat •   │               │
│        │  Model Inference • Settings          │               │
│        └─────┬──────────┬──────────┬─────────┘               │
│              │          │          │                          │
│     ┌────────▼───┐ ┌────▼─────┐ ┌──▼────────────┐            │
│     │  ML Model  │ │   RAG    │ │ Evidence Flow │            │
│     │            │ │  Engine  │ │               │            │
│     │ MLP        │ │          │ │ ┌───────────┐ │            │
│     │ XGBoost    │ │ JSON KB  │ │ │  AWS S3   │ │            │
│     │ Ensemble   │ │ Embedding│ │ │  (files)  │ │            │
│     │ (Soft Vote)│ │ Retrieval│ │ └───────────┘ │            │
│          ▲         │ + LLM    │ │ ┌───────────┐ │            │
│                    └──────────┘ │ │ Firebase  │ │            │
│                                 │ │ (metadata)│ │            │
│                                 │ └───────────┘ │            │
│                                 └───────────────┘            │
│          │                                                    │
│          │ downloads model (private token)                    │
│   ┌──────┴──────────────┐                                     │
│   │ 🤗 Hugging Face Hub │   Backend hosted on Render          │
│   │ (private model repo)│                                     │
│   └─────────────────────┘                                     │
└───────────────────────────────────────────────────────────────┘
```

---

## 🛠 Tech Stack

### AI & Machine Learning
| Technology | Purpose |
|---|---|
| Python | Core language for ML and backend |
| TensorFlow / Keras | MLP neural network |
| XGBoost | Gradient boosting classifier |
| scikit-learn | Preprocessing, soft voting ensemble, evaluation |
| Sentence embeddings | Semantic matching for the RAG chatbot |
| Hugging Face Hub | Private model hosting and versioning |

### Backend
| Technology | Purpose |
|---|---|
| FastAPI | Entire backend: auth, alerts, evidence, chatbot, inference |
| Uvicorn | ASGI server |
| Pydantic | Request/response validation |
| AWS S3 (boto3) | Evidence file storage |
| Firebase Firestore | Evidence metadata and app data |
| Render | Cloud hosting for the FastAPI backend |

### Mobile Application
| Technology | Purpose |
|---|---|
| React Native (Expo) | Cross-platform mobile app (Android & iOS) |
| TypeScript | Type-safe app code |
| i18n | Multi-language support (English, Urdu, Roman Urdu, Arabic) |

---

## 📁 Project Structure

> Adjust folder names below to match your actual repository.

```
ElectraGuard/
│
├── 📁 backend/                     # FastAPI backend
│   ├── main.py                     # App entry point
│   ├── routers/
│   │   ├── auth.py                 # Authentication
│   │   ├── alerts.py               # Alerts & cases
│   │   ├── evidence.py             # Evidence upload/view (S3 + Firebase)
│   │   ├── chat.py                 # RAG chatbot endpoint
│   │   └── predict.py              # Theft prediction endpoint
│   ├── services/
│   │   ├── model_loader.py         # Downloads model from Hugging Face (private token)
│   │   ├── s3_service.py           # AWS S3 integration
│   │   ├── firebase_service.py     # Firebase metadata handling
│   │   └── rag_service.py          # Embedding + retrieval logic
│   ├── data/
│   │   └── knowledge_base.json     # Scraped Pakistani legal knowledge base
│   └── requirements.txt
│
├── 📁 ml/                          # Model training
│   ├── train_mlp.py
│   ├── train_xgboost.py
│   ├── train_ensemble.py           # Soft voting ensemble
│   └── (trained models are uploaded to Hugging Face Hub, not stored in this repo)
│
├── 📁 scraper/                     # Legal website scraping scripts
│
├── 📁 mobile-app/                  # React Native (Expo) app
│   ├── app.json
│   ├── 📁 screens/                 # Consumer, Admin, Auth screens
│   ├── 📁 components/
│   ├── 📁 locales/                 # en, ur, roman-ur, ar translations
│   ├── 📁 theme/                   # Light / dark themes
│   └── package.json
│
├── 📁 screenshots/                 # App screenshots used in README
│
└── README.md
```

---

## 👥 Portals

### 🔴 Admin Portal
- View and manage all registered consumer accounts
- Review cases and **view evidence** uploaded by consumers
- Upload admin-side evidence against cases
- Monitor system-wide anomaly alerts and history
- Analytics dashboard with usage trends
- Manage roles and permissions

### 🔵 Consumer Portal
- Personal electricity consumption dashboard
- Real-time alerts when suspicious activity is detected
- **Upload and view evidence** for their own cases
- Legal chatbot for questions in natural language
- Alert and case history
- Profile, language, and theme settings

---

## 🧠 AI & Machine Learning

### Dataset
Models are trained on **real-world China grid station electricity consumption data**, where each customer's consumption history is labeled as normal or theft.

### Models

| Model | Type | Role |
|---|---|---|
| **MLP** | Neural network (TensorFlow/Keras) | Learns non-linear consumption patterns |
| **XGBoost** | Gradient boosted trees | Strong on tabular and engineered features |
| **Ensemble (Soft Voting)** | Combines MLP + XGBoost probabilities | Best overall, balances weaknesses of each model |

**Final result:** the **soft voting ensemble** gave the best performance with **94% accuracy**.

### Model Hosting & Inference

Trained models are not bundled with the backend. They are stored in a **private Hugging Face repository**:

```
FastAPI server starts on Render
        │
        ▼
Authenticates with Hugging Face using a private token (HF_TOKEN)
        │
        ▼
Downloads the trained model files from the private repo
        │
        ▼
Loads the model into memory
        │
        ▼
Incoming requests → preprocessing → prediction → alert
```

This keeps the repository lightweight, protects the trained model from public access, and lets the model be updated without redeploying the backend code.

### Pipeline

```
Raw Consumption Data
        │
        ▼
┌───────────────────┐
│   Preprocessing   │  ← Cleaning, normalization, feature engineering
└───────────────────┘
        │
   ┌────┴─────┐
   ▼          ▼
┌──────┐  ┌─────────┐
│ MLP  │  │ XGBoost │
└──┬───┘  └────┬────┘
   └─────┬─────┘
         ▼
┌───────────────────┐
│   Soft Voting     │  ← Averages predicted probabilities
│     Ensemble      │
└───────────────────┘
         │
      ┌──┴──┐
   Normal  Theft
             │
             ▼
      🚨 Alert Triggered
```

---

## 🤖 RAG Chatbot

The chatbot uses **Retrieval-Augmented Generation (RAG)** so answers are based on real legal content instead of the model's guesses.

### How it works

```
1. Scraping        →  Pakistani legal websites are scraped to build the knowledge base
2. Storage         →  Content is cleaned and saved as JSON
3. Server startup  →  Knowledge base JSON is loaded into memory
4. User query      →  The question is converted into an embedding
5. Retrieval       →  The query embedding is matched against knowledge base embeddings
6. Generation      →  Top matching passages are passed to the LLM as context
7. Response        →  The user gets a grounded, relevant answer
```

**Capabilities:**
- Explains electricity theft laws and legal procedures in Pakistan
- Helps users understand what an alert means and what to do next
- Answers in the user's selected language
- Reduces hallucination by grounding answers in retrieved sources

---

## 📂 Evidence Management

Evidence handling is designed so that both sides of a case can access proof transparently.

```
Consumer / Admin
      │  uploads photo or document
      ▼
┌──────────────┐
│   FastAPI    │
└───┬──────┬───┘
    │      │
    ▼      ▼
┌────────┐ ┌──────────────────┐
│ AWS S3 │ │ Firebase         │
│ (file) │ │ (metadata: case, │
│        │ │ uploader, time,  │
│        │ │ file URL/key)    │
└────────┘ └──────────────────┘
```

- **Files** are stored in an AWS S3 bucket
- **Metadata** (case ID, uploader, role, timestamp, file key, type) is stored in Firebase Firestore, so evidence can be listed and retrieved at any time
- **Consumers** can view and upload evidence for their own cases
- **Admins** can view evidence across cases and add their own
- Camera capture is supported for photographing meter evidence

---

## 🌍 Multi-Language & Theme Support

From **System Settings** inside the app, users can choose:

| Language | Notes |
|---|---|
| English | Default |
| اردو (Urdu) | Right-to-left layout |
| Roman Urdu | Urdu written in Latin script |
| العربية (Arabic) | Right-to-left layout |

Users can also switch between **light and dark themes**. Preferences are saved and applied on the next launch.

---

## 🔐 Authentication & Security

- **Password Hashing** — passwords are hashed before storage, never saved in plain text
- **Token-Based Authentication** — secure, stateless sessions
- **Role-Based Access Control** — Admin and Consumer roles with separated permissions
- **Private Hugging Face Repo** — the model is only downloadable using a secret access token stored in environment variables
- **Private S3 Bucket** — evidence files are not public; access is controlled through the backend
- **Firebase Security Rules** — protect stored metadata
- **Secrets in environment variables** — API keys and credentials are never committed

---

## 🚀 Installation

### Prerequisites

- Python 3.10+
- Node.js v18+
- Expo CLI
- AWS account with an S3 bucket
- Firebase project
- Hugging Face account with an access token (for the private model repo)
- Render account (for deployment)
- LLM API key (for the chatbot)

### 1. Clone the Repository

```bash
git clone https://github.com/MuhammadAsadKhan-11/ElectraGuard.git
cd ElectraGuard
```

### 2. Set Up the FastAPI Backend

```bash
cd backend
python -m venv env
# Windows
env\Scripts\activate
# macOS / Linux
source env/bin/activate

pip install -r requirements.txt
```

Create a `.env` file in `backend/` (see [Environment Variables](#-environment-variables)), then run:

```bash
uvicorn main:app --reload --port 8000
```

Interactive API docs will be available at `http://localhost:8000/docs`.

### 3. Set Up the Mobile App

```bash
cd mobile-app
npm install
npx expo start
```

Scan the QR code with **Expo Go**, or press `a` for Android emulator / `i` for iOS simulator.

Set the backend URL in the app config (for example `API_BASE_URL=http://<your-ip>:8000`).

---

## 🔑 Environment Variables

> ⚠️ Never commit `.env` files or Firebase/AWS credentials to GitHub. Make sure they are listed in `.gitignore`.

| Variable | Description |
|---|---|
| `JWT_SECRET` | Secret key for signing tokens |
| `AWS_ACCESS_KEY_ID` | AWS access key |
| `AWS_SECRET_ACCESS_KEY` | AWS secret key |
| `AWS_REGION` | AWS region of the S3 bucket |
| `S3_BUCKET_NAME` | Bucket used for evidence storage |
| `FIREBASE_PROJECT_ID` | Firebase project ID |
| `FIREBASE_PRIVATE_KEY` | Firebase service account private key |
| `FIREBASE_CLIENT_EMAIL` | Firebase service account email |
| `LLM_API_KEY` | API key for the chatbot's language model |
| `HF_TOKEN` | Hugging Face access token to download the private model |
| `HF_MODEL_REPO` | Hugging Face repo ID that contains the model (e.g. `username/electraguard-model`) |

---

## 📡 API Documentation

FastAPI generates interactive documentation automatically:

- **Swagger UI:** `/docs`
- **ReDoc:** `/redoc`

> The endpoints below are examples. Update them to match your actual routes.

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/auth/register` | Register a new user |
| `POST` | `/auth/login` | Login and receive a token |
| `POST` | `/predict` | Submit consumption data, get theft prediction |
| `GET` | `/alerts` | Get alerts for the authenticated user |
| `POST` | `/evidence/upload` | Upload evidence (file to S3, metadata to Firebase) |
| `GET` | `/evidence/{case_id}` | List evidence for a case |
| `POST` | `/chat` | Ask the RAG chatbot a question |
| `GET` | `/users` | List all users (Admin only) |

**Example: POST /chat**

```json
{
  "message": "What is the legal penalty for electricity theft in Pakistan?",
  "language": "en"
}
```

---

## ☁️ Deployment

### Backend on Render

1. Push the `backend/` folder to GitHub
2. Go to [render.com](https://render.com) → **New → Web Service** and connect the repository
3. **Build command:** `pip install -r requirements.txt`
4. **Start command:** `uvicorn main:app --host 0.0.0.0 --port $PORT`
5. Add all environment variables (AWS, Firebase, `JWT_SECRET`, `LLM_API_KEY`, `HF_TOKEN`, `HF_MODEL_REPO`) in Render's **Environment** settings
6. Deploy

### Model on Hugging Face

1. Create a **private** model repository on [huggingface.co](https://huggingface.co)
2. Upload the trained model files
3. Generate a **read-only access token** and add it to Render as `HF_TOKEN`
4. On startup, the backend downloads the model and serves predictions

### Mobile App

Update the app's `API_BASE_URL` to the deployed Render URL.

> 💡 On startup, the server loads the legal knowledge base JSON and downloads the model, so the first boot (or wake-up after inactivity on Render's free tier) may take some time.

---

## 🤝 Contributing

Contributions are welcome!

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/your-feature-name`
3. Commit your changes: `git commit -m "Add: your feature description"`
4. Push the branch: `git push origin feature/your-feature-name`
5. Open a Pull Request

---

## 📄 License

This project is licensed under the MIT License.

---

## 👨‍💻 Author

**Muhammad Asad Khan**
AI Engineer & Full-Stack Developer

[![GitHub](https://img.shields.io/badge/GitHub-MuhammadAsadKhan--11-181717?style=flat-square&logo=github)](https://github.com/MuhammadAsadKhan-11)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0077B5?style=flat-square&logo=linkedin)](https://www.linkedin.com/in/your-profile)
