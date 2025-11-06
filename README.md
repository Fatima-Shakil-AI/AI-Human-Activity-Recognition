# AI-based Human Activity Recognition (HAR)

This project detects and classifies human activities (walking, sitting, waving, etc.) from video using **AI + Computer Vision**.

## Features
- Skeleton/keypoint extraction using **MediaPipe Pose**
- Sequence classification using **LSTM neural networks**
- Real-time predictions for uploaded videos
- Visualizes training accuracy and predicted activity probabilities
- Works with single or multiple sequences

## Technologies
- Python
- TensorFlow / Keras
- MediaPipe / OpenCV
- NumPy / Matplotlib

## How to Run
1. Open the notebook in [Google Colab](https://colab.research.google.com/)
2. Upload a video or use sample dataset
3. Run all cells to extract keypoints, train the LSTM model, and see predictions
4. Observe predicted activity class and probability distribution chart

## Screenshots
![Skeleton Detection Example](screenshots/skeleton_example.png)  <!-- optional image -->

## Potential Improvements
- Use **larger datasets** like KTH, HMDB51 for realistic activity recognition
- Replace LSTM with **Transformer-based sequence model** for higher accuracy
- Real-time webcam predictions
- Add **interactive dashboard** to visualize multiple activity sequences

## References
- [MediaPipe Pose](https://google.github.io/mediapipe/solutions/vision/pose.html)
- [UCI HAR Dataset](https://archive.ics.uci.edu/ml/datasets/human+activity+recognition+using+smartphones)
- [TensorFlow LSTM Documentation](https://www.tensorflow.org/guide/keras/rnn)
