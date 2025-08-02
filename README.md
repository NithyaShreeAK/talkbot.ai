# Healthcare Chatbot – Voice-Enabled Symptom Checker

A voice-integrated healthcare chatbot that uses machine learning to predict diseases based on user symptoms. This system aims to improve accessibility and enhance the user experience by supporting early-stage health awareness using Decision Tree and Support Vector Machine (SVM) classifiers.

---

## Table of Contents

1. Project Overview  
2. Features  
3. Datasets Used  
4. Machine Learning Models and Accuracy  
5. Voice Integration  
6. Installation and Setup  
7. How to Run  
8. Future Enhancements  

---

## Project Overview

This chatbot assists users in identifying potential diseases based on their reported symptoms using machine learning algorithms and text-to-speech functionality. The project is designed to facilitate early disease identification through a conversational interface enhanced with voice prompts and responses.

---

## Features

- Predicts diseases based on symptom input using trained ML models  
- Integrates voice output for user interaction using `gTTS` and `playsound`  
- Provides severity levels and precautionary steps for reported symptoms  
- Lightweight and interactive terminal-based application

---

## Datasets Used

All datasets were sourced from Kaggle. A brief description of each is provided below:

| Dataset File               | Description                          | Dimensions     |
|----------------------------|--------------------------------------|----------------|
| `dataset.csv`              | Main dataset with symptoms and diseases | 4921 × 133  |
| `symptom_severity.csv`     | Severity ratings of individual symptoms | 133 × 2     |
| `symptom_precaution.csv`   | Precautionary steps for each disease   | 41 × 5      |
| `symptom_description.csv`  | Descriptions of diseases               | 41 × 2      |

---

## Machine Learning Models and Accuracy

| Model                    | Training Accuracy | Cross-Validation Mean Accuracy |
|--------------------------|-------------------|---------------------------------|
| Decision Tree Classifier | 1.00              | 0.975                           |
| Support Vector Machine   | 1.00              | 1.00                            |

The Decision Tree Classifier was selected for deployment due to its simplicity, interpretability, and efficient performance on the provided dataset.

---

## Voice Integration

- **Technology:** Google Text-to-Speech (gTTS) for text-to-speech conversion, and `playsound` for audio playback  
- **Purpose:** Enhances accessibility by providing auditory prompts and responses  
- **Supported Language:** English  
- **Platform Dependency:** macOS requires `pyobjc` for the `playsound` module to function correctly

---

## Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/yourusername/healthcare-chatbot.git
cd healthcare-chatbot

2. Create and activate a virtual environment
python3.12 -m venv venv
source venv/bin/activate

3. Install the required Python packages
pip install pandas scikit-learn gTTS playsound==1.2.2 pyobjc

After activating the virtual environment, execute the following command:
python chat_bot.py

Future Enhancements
Integration with verified healthcare APIs for medical validation and treatment suggestions
Expansion to support multiple languages for broader accessibility
Development of a web or mobile-based graphical user interface (GUI)
Exploration of deep learning models for improved accuracy and scalability

