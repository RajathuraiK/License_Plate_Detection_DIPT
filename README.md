# License_Plate_Detection_DIPT

# 🚗 Russian License Plate Detection and Blurring using OpenCV

## 1. Project Overview

This experiment demonstrates automatic vehicle license plate detection and privacy protection using **Python and OpenCV**. It uses the Haar Cascade Classifier to identify license plate regions in an input image and applies image blurring techniques to conceal the detected registration numbers.

The project demonstrates fundamental concepts of computer vision, object detection, image processing, and privacy preservation.

## 2. Aim

To detect vehicle license plates in an input image using the Haar Cascade Classifier and blur the detected license plate regions using OpenCV.

## 3. Objectives

- To understand object detection using Haar Cascade Classifiers.
- To load and process vehicle images using OpenCV.
- To convert colour images into grayscale for detection.
- To identify license plate regions using `detectMultiScale()`.
- To apply Gaussian or median blurring to detected license plate regions.
- To understand the practical application of computer vision in protecting personal information.

## 4. Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| OpenCV | Image processing and object detection |
| NumPy | Numerical and array operations |
| Matplotlib | Image visualization |
| Haar Cascade | License plate detection |
| Jupyter Notebook | Development environment |

## 5. Requirements

Install the required Python libraries:

```bash
pip install opencv-python numpy matplotlib
```

Download the Haar Cascade XML classifier:

[haarcascade_russian_plate_number.xml](https://raw.githubusercontent.com/opencv/opencv/master/data/haarcascades/haarcascade_russian_plate_number.xml)

### Required Files

Keep the following files in your project directory:

```text
Russian-Plate-Detection/
│
├── License_Plate_Blurring.ipynb
├── car.jpg
└── haarcascade_russian_plate_number.xml
```

## 6. Working Principle

The experiment follows these steps:

1. **Image Acquisition:** Load the input vehicle image using OpenCV.
2. **Preprocessing:** Convert the original image into grayscale to simplify detection.
3. **Contrast Enhancement:** Apply histogram equalization to improve image contrast.
4. **Classifier Loading:** Load the Haar Cascade XML classifier.
5. **License Plate Detection:** Use `detectMultiScale()` to identify possible license plate regions.
6. **Region Extraction:** Extract the detected license plate area using its coordinates `(x, y, w, h)`.
7. **Image Blurring:** Apply Gaussian or median filtering to conceal the registration number.
8. **Image Reconstruction:** Replace the original license plate region with the blurred region.
9. **Visualization:** Display the final processed image using Matplotlib.

## 7. Algorithm

```text
        Start
          |
          v
    Import Libraries
          |
          v
      Load Image
          |
          v
   Convert to Grayscale
          |
          v
  Apply Histogram Equalization
          |
          v
 Load Haar Cascade Classifier
          |
          v
   Detect License Plates
          |
          v
  Extract Detected Plate Region
          |
          v
     Apply Blur Filter
          |
          v
 Replace Original Plate Region
          |
          v
 Display Blurred Output Image
          |
          v
         Stop
```

## 8. Key OpenCV Functions

| Function | Description |
|---|---|
| `cv2.imread()` | Reads the input image. |
| `cv2.cvtColor()` | Converts the image from BGR to grayscale. |
| `cv2.equalizeHist()` | Improves image contrast. |
| `cv2.CascadeClassifier()` | Loads the Haar Cascade classifier. |
| `detectMultiScale()` | Detects license plate regions. |
| `cv2.GaussianBlur

# OUTPUT

## Detect plate
![alt text](output-01.png)

## Detect plate and blur
![alt text](output-02.png)