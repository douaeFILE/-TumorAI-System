# 🧠 TumorAI System

### Brain Tumor Detection, Segmentation and Medical Report Generation

**Deep Learning | Medical Imaging | ConvNeXt | U-Net++ | RAG | LLM | React | Vite | Tailwind CSS**

TumorAI System est un système d’intelligence artificielle médical conçu pour analyser des images IRM cérébrales.
Le projet ne se limite pas à la classification et à la segmentation des tumeurs cérébrales, mais intègre également un module de génération automatique de rapport médical basé sur RAG et LLM, ainsi qu’une interface web moderne pour faciliter l’utilisation du système.

---
📥 Project Resources

📁 Complete Project (Google Drive)
https://drive.google.com/drive/folders/**[YOUR_DRIVE_LINK](https://drive.google.com/file/d/1zwFoHIZJhhOxcWYCVFr6ltM_r8Y_Q4Dp/view?usp=drive_link)**

## 📋 Table of Contents

* Overview
* Key Features
* Architecture
* Dataset
* Models Used
* Methodology
* Evaluation Results
* Frontend
* Project Structure
* Quick Start
* Outputs
* Technical Stack
* Future Work
* Acknowledgments

---

## 🎯 Overview

Ce projet vise à développer un système intelligent capable de :

* détecter la présence ou l’absence d’une tumeur cérébrale ;
* classifier le type de tumeur ;
* segmenter la région tumorale ;
* agréger les résultats de classification et de segmentation ;
* générer automatiquement un rapport médical interprétable ;
* fournir une interface web permettant à l’utilisateur d’interagir facilement avec le système.

Le système prend en entrée une image IRM cérébrale et produit une sortie structurée contenant les résultats de classification, de segmentation et un rapport médical généré.

---

## ✨ Key Features

* **Brain Tumor Classification** : classification multi-classes avec ConvNeXt-Tiny.
* **Tumor Segmentation** : génération d’un masque tumoral avec U-Net++.
* **Medical Report Generation** : génération automatique de rapport médical.
* **RAG + LLM Integration** : enrichissement du rapport à partir de connaissances médicales.
* **Interactive Frontend** : interface web moderne développée avec React, Vite et Tailwind CSS.
* **REST API Communication** : communication entre frontend et backend via Axios.
* **JSON and TXT Export** : sauvegarde des résultats sous formats structurés.
* **End-to-End Pipeline** : pipeline complet depuis l’image IRM jusqu’au rapport final.

---

## 🏗️ Architecture

Le système suit le pipeline suivant :

```text
Brain MRI Image
        ↓
Frontend Web Interface
React + Vite + Tailwind CSS
        ↓
Backend API
        ↓
Classification Model
ConvNeXt-Tiny
        ↓
Tumor Type + Confidence
        ↓
Segmentation Model
U-Net++
        ↓
Tumor Mask
        ↓
Aggregation
        ↓
RAG + LLM
        ↓
Medical Report
        ↓
JSON / TXT Export
```

---

## 🧠 Dataset

Le projet utilise le dataset :

**BRISC 2025: Brain Tumor MRI Dataset for Segmentation and Classification**

Ce dataset contient des images IRM cérébrales annotées par des experts pour les tâches de classification et de segmentation.

Pour la classification, les images sont organisées en quatre classes :

```text
glioma
meningioma
pituitary
no_tumor
```

Structure utilisée :

```text
classification_task/
   train/
      glioma/
      meningioma/
      pituitary/
      no_tumor/

   test/
      glioma/
      meningioma/
      pituitary/
      no_tumor/
```

---

## 🤖 Models Used

### Classification Model

Le modèle utilisé pour la classification est :

```text
ConvNeXt-Tiny
```

ConvNeXt-Tiny est un modèle pré-entraîné sur ImageNet.
Dans ce projet, la tête de classification a été adaptée de 1000 classes vers 4 classes médicales.

Le fine-tuning a été réalisé sur l’ensemble du modèle :

```text
Backbone + Classification Head
```

### Segmentation Model

Le modèle utilisé pour la segmentation est basé sur :

```text
U-Net++ with EfficientNet-B3 backbone
```

Il permet de générer un masque indiquant la région tumorale dans l’image IRM.

---

## ⚙️ Methodology

### 1. Data Preprocessing

Les images ont été prétraitées comme suit :

* conversion en niveaux de gris ;
* redimensionnement en 224×224 ;
* conversion en 3 canaux ;
* normalisation selon ImageNet ;
* data augmentation sur l’ensemble train.

### 2. Fine-Tuning

Le modèle ConvNeXt-Tiny a été fine-tuné avec :

```text
Loss Function: CrossEntropyLoss
Optimizer: AdamW
Epochs: 2
```

À chaque epoch :

* passage complet sur le dataset d’entraînement ;
* calcul de la loss ;
* backpropagation ;
* mise à jour des poids ;
* validation du modèle ;
* sauvegarde du meilleur modèle.

### 3. Evaluation

L’évaluation a été réalisée sur l’ensemble de test avec :

* Accuracy
* Precision
* Recall
* F1-score
* Confusion Matrix

---

## 📊 Evaluation Results

Résultats obtenus sur 1000 images de test :

```text
              precision    recall  f1-score   support

glioma           0.96      0.91      0.94       254
meningioma       0.92      0.96      0.94       306
no_tumor         0.97      0.99      0.98       140
pituitary        0.98      0.98      0.98       300

accuracy                             0.96      1000
macro avg        0.96      0.96      0.96      1000
weighted avg     0.96      0.96      0.96      1000
```

Ces résultats montrent que le modèle généralise bien sur des données jamais vues pendant l’entraînement.

---

## 🖥️ Frontend

Le frontend de **TumorAI System** a été développé avec une stack moderne basée sur React.

### Technologies utilisées

* **React 19** : création de l’interface utilisateur.
* **Vite** : outil de développement rapide et système de build.
* **Tailwind CSS 4** : conception d’une interface moderne et responsive.
* **React Router DOM** : gestion de la navigation entre les pages.
* **Axios** : communication avec le backend via des requêtes HTTP.
* **Framer Motion** : animations fluides de l’interface.
* **Lucide React** : icônes modernes pour l’interface.
* **ESLint** : vérification de la qualité du code.

### Communication avec le backend

Le frontend communique avec le backend via des routes API configurées avec un proxy Vite :

```text
/api  → http://localhost:8015
/data → http://localhost:8015
```

Cela permet à l’interface web d’envoyer une image IRM au backend, puis d’afficher les résultats retournés par le pipeline :

* classification ;
* segmentation ;
* masque tumoral ;
* rapport médical généré ;
* fichiers exportés JSON/TXT.

---

## 📁 Project Structure

```text
TumorAI_System/
│
├── main.py
│
├── services/
│   ├── classification/
│   │   ├── model.py
│   │   └── inference.py
│   │
│   ├── segmentation/
│   │   ├── model.py
│   │   └── inference.py
│   │
│   ├── rag/
│   │   ├── get_llm.py
│   │   └── report_generator.py
│   │
│   └── reporting/
│       ├── json_exporter.py
│       └── txt_exporter.py
│
├── preprocessing/
│   ├── classification_preprocessing.py
│   └── segmentation_preprocessing.py
│
├── core/
│   └── aggregator.py
│
├── models/
│   ├── classification/
│   │   └── convnext_modeladopte.pth
│   │
│   └── segmentation/
│       └── unetplusplus_efficientnetb3_imagenet_best.pth
│
├── data/
│   └── outputs/
│       ├── masks/
│       └── reports/
│
├── frontend/
│   ├── package.json
│   ├── vite.config.js
│   ├── index.html
│   └── src/
│
├── requirements.txt
└── README.md
```

---

## 🚀 Quick Start

### 1. Clone the repository

```bash
git clone https://github.com/your-username/TumorAI_System.git
cd TumorAI_System
```

### 2. Backend setup

Create virtual environment:

```bash
python -m venv venv
```

Activate environment:

Windows:

```bash
venv\Scripts\activate
```

Linux / Mac:

```bash
source venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Run backend:

```bash
python main.py
```

---

### 3. Frontend setup

Go to the frontend folder:

```bash
cd frontend
```

Install frontend dependencies:

```bash
npm install
```

Run frontend development server:

```bash
npm run dev
```

The frontend will run with Vite and communicate with the backend through the configured proxy.

---

### 4. Run the pipeline directly

```python
from main import run_pipeline

result = run_pipeline("path/to/brain_mri.jpg")

print(result)
```

---

## 📤 Outputs

The final system returns:

```json
{
  "classification": {
    "tumor_present": true,
    "confidence": 0.97,
    "tumor_type": "glioma"
  },
  "segmentation": {
    "mask_path": "data/outputs/masks/image_mask.png",
    "pixel_spacing": [1.0, 1.0]
  },
  "aggregated_result": {
    "tumor_type": "glioma",
    "tumor_location": "detected region",
    "tumor_size": "estimated size"
  },
  "medical_report": "Generated medical report text",
  "json_report_path": "data/outputs/reports/report.json",
  "txt_report_path": "data/outputs/reports/report.txt"
}
```

---

## 🛠️ Technical Stack

### Backend / AI

* Python
* PyTorch
* TIMM
* OpenCV
* NumPy
* PIL
* ConvNeXt-Tiny
* U-Net++
* RAG
* LLM
* JSON / TXT Reporting

### Frontend

* React 19
* Vite
* Tailwind CSS 4
* React Router DOM
* Axios
* Framer Motion
* Lucide React
* ESLint

---

## 🔮 Future Work

* Utiliser des images IRM 3D.
* Tester des modèles plus avancés.
* Améliorer l’explicabilité du modèle avec Grad-CAM.
* Améliorer l’interface web.
* Intégrer le système dans une API médicale complète.
* Ajouter une validation clinique avec des experts.

---

## ⚠️ Disclaimer

Ce projet est réalisé dans un cadre académique.
Il ne remplace pas l’avis d’un professionnel de santé.
Toute décision médicale doit être validée par un médecin spécialiste.

---

## 🙏 Acknowledgments

Ce projet a été réalisé dans le cadre du module Deep Learning.
Nous remercions notre professeure pour son encadrement, ainsi que toutes les personnes ayant contribué à la réalisation de ce travail.
