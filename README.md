# vehicle-detection-using-YOLO-CNN-openCV
import cv2 from ultralytics import YOLO from google.colab.patches import cv2_imshow  model = YOLO(     "/content/Vehicle_Detection/YOLO_Training/weights/best.pt" )  image_path = image_paths[0]  results = model.predict(     source=image_path,     conf=0.25 )  annotated = results[0].plot()  cv2_imshow(annotated)
