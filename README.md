# Voice and Text Emotion Analysis

This project analyzes **both text and voice inputs** to detect human emotions. It uses Natural Language Processing (NLP) for text and Audio Feature Extraction for voice to classify emotions into categories such as **Happy, Sad, Angry, Neutral, Positive,** and **Negative**.  
The goal is to understand emotional tone in user input and provide meaningful emotional insights.

---

## 🎯 Features

- **Text Emotion Analysis**  
  Users can type or paste text to instantly detect emotional sentiment.

- **Voice Emotion Analysis**  
  Records user voice, extracts acoustic features, and classifies emotional tone.

- **Multiple Emotion Categories**  
  Supports:  
  `Happy`, `Angry`, `Sad`, `Neutral`, `Positive`, `Negative`.

- **User-Friendly Interface**  
  Simple and interactive UI for smooth usage.

- **Fast and Real-Time Processing**  
  Designed to work efficiently on local systems.

---

## 🧠 How It Works

| Input Type | Technique Used | Output |
|-----------|----------------|--------|
| Text      | NLP & Sentiment Model | Emotion category label |
| Voice     | Audio Signal Processing + Classifier | Emotion category label |

### Text Analysis Steps
1. Input text is cleaned and tokenized
2. Sentiment features are extracted
3. A classification model predicts the emotion

### Voice Analysis Steps
1. Audio is recorded or uploaded
2. MFCC / spectral features are extracted
3. Model classifies emotion based on voice tone

---

## 🛠️ Technologies Used

- **Python**
- **NLP / Sentiment Analysis**
- **Speech Processing (Librosa, SpeechRecognition)**
- **Machine Learning Model**
- **Flask / Streamlit (if UI present)**

---

## 📦 Project Structure (Example)

