# Vehicle Detection and Classification Using CNN, YOLO and OpenCV

## Project Description

This project focuses on vehicle detection and classification using Deep Learning and Computer Vision techniques. It combines Convolutional Neural Networks (CNN), YOLO (You Only Look Once), and OpenCV to process vehicle images, classify vehicle categories, and detect vehicles using bounding boxes.

## Technologies Used

- Python
- Google Colab
- TensorFlow / Keras
- YOLO (Ultralytics)
- OpenCV
- NumPy
- Matplotlib
- Scikit-learn

## Dataset

Kaggle Dataset: [Vehicle Detection Image Dataset](https://www.kaggle.com/datasets/pkdarabi/vehicle-detection-image-dataset)

The dataset is downloaded using KaggleHub.

## Project Workflow

1. Dataset downloading and exploration.
2. Image preprocessing using OpenCV.
3. Image resizing and RGB conversion.
4. Grayscale conversion.
5. Image rotation and flipping.
6. Image augmentation.
7. CNN model training for vehicle classification.
8. YOLO model training for vehicle detection.
9. Model evaluation and performance analysis.
10. Vehicle detection visualization.

## Models

### CNN
Used for vehicle image classification.

### YOLO
Used for detecting vehicles and drawing bounding boxes.

### OpenCV
Used for image processing and visualization.

## Evaluation Metrics

- CNN accuracy
- CNN loss
- Precision
- Recall
- F1-score
- YOLO mAP50
- YOLO mAP50-95

## Project Structure

```text
Vehicle-Detection-CNN-YOLO-OpenCV/
├── notebooks/
├── src/
├── results/
├── README.md
├── requirements.txt
└── .gitignore
```

## How to Run

1. Open the notebook in Google Colab.
2. Install the required libraries.
3. Download the dataset using KaggleHub.
4. Execute the preprocessing cells.
5. Train the CNN and YOLO models.
6. Evaluate the models and test vehicle detection.

## Future Enhancements

- Real-time vehicle detection using webcam.
- Vehicle counting.
- Traffic monitoring.
- Integration with a web application.

## Author

Pidakale Sravanthi

## License

Add an appropriate license after checking the dataset's usage terms.
