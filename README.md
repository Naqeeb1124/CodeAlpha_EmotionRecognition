# Emotion Recognition from Audio

This project extracts features from audio files to recognize human emotions (Happy, Sad, Angry).

## Features
- **Feature Extraction**: Uses **MFCC (Mel-frequency cepstral coefficients)** to represent audio signals.
- **Robustness**: Includes a synthetic audio generator to ensure the pipeline works even if specific \.wav\ files are missing.
- **Model**: Uses a \RandomForestClassifier\ for classification.
- **Visualization**: Generates \mfcc_example.png\ to visualize the audio features and \confusion_matrix.png\ for results.

## Requirements
- librosa
- numpy
- scikit-learn
- matplotlib

## How to Run
1. Navigate to this directory:
   \\\ash
   cd CodeAlpha_EmotionRecognition
   \\\
2. Install dependencies:
   \\\ash
   pip install -r requirements.txt
   \\\
3. Run the script:
   \\\ash
   python CodeAlpha_EmotionRecognition.py
   \\\
