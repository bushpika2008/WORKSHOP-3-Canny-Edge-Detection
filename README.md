# WORKSHOP-3-Canny-Edge-Detection
# Canny Edge Detection Using Python and OpenCV
### Name : BUSHPIKA C
### Reg No : 212225230038

## 1. Aim
To implement the Canny Edge Detection algorithm on a sample image using Python and OpenCV to identify the edges and boundaries of objects.

## 2. Technologies Used
- Python
- OpenCV
- NumPy
- Matplotlib

## 3. Algorithm / Procedure
1. Import the required libraries.
2. Read the input image.
3. Convert the image into grayscale.
4. Apply Gaussian Blur to remove noise.
5. Apply the Canny Edge Detection algorithm.
6. Display and save the detected edges.
7. Compare the results using different threshold values.

## 4. Python Code
```
import cv2
import matplotlib.pyplot as plt
```
```
img = cv2.imread('bush.jpeg',cv2.IMREAD_GRAYSCALE)
```
```
blurred =cv2.GaussianBlur(img, (5,5),0)
```
```
edges = cv2.Canny(blurred, 50, 150)
```
```
plt.figure(figsize=(10,5))
plt.subplot(121),plt.imshow(img, cmap='gray')
plt.title('Original Image'), plt.axis('off')
plt.subplot(122),plt.imshow(edges, cmap='gray')
plt.title('Detected Edges'), plt.axis('off')
plt.show()
```

## 5. Output
The output displays:

<img width="671" height="407" alt="image" src="https://github.com/user-attachments/assets/54cb8bd7-ff1b-4911-ab79-cd796b93a48f" />


The Canny algorithm detects the boundaries of objects and displays the edges in white against a black background.

## 6. Discussion of Detected Edges
Canny Edge Detection identifies the boundaries of objects by detecting sudden changes in image intensity.

It successfully detects object outlines, shapes, corners and important details while reducing unwanted noise.

## 8. Advantages
- Detects clear object boundaries.
- Reduces noise using Gaussian Blur.
- Provides accurate edge detection.
- Useful in image processing and computer vision.

## 9. Applications
- Object detection
- Face recognition
- Medical image processing
- Traffic sign detection
- Computer vision systems

## 10. Conclusion
The Canny Edge Detection algorithm was successfully implemented using Python and OpenCV. It detects the edges and boundaries of objects effectively. Different threshold values affect the number of edges detected and the clarity of the output.
