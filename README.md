# Experiment 7: Record-Hough Transform

### Name: Parani Bala M
### Reg.no: 212224230192

## Aim
To implement the Hough Transform technique using Python and OpenCV to detect straight lines in an image.

## Objectives
- To read and display an input image.
- To convert a color image into a grayscale image.
- To detect edges using the Canny Edge Detector.
- To apply the Probabilistic Hough Line Transform.
- To identify straight lines in an image.

## Algorithm
1. Start the program.
2. Import OpenCV, NumPy, and Matplotlib libraries.
3. Read the input image using `cv2.imread()`.
4. Convert the input image into grayscale using `cv2.cvtColor()`.
5. Display the original input image.
6. Display the grayscale image.
7. Apply Canny Edge Detection using threshold values 50 and 150.
8. Display the detected edges.
9. Apply the Probabilistic Hough Line Transform using `cv2.HoughLinesP()`.
10. Store the detected line coordinates in the variable `lines`.
11. Stop the program.

## Program

```python
import cv2
import numpy as np
import matplotlib.pyplot as plt

image = cv2.imread('Qn_7_.jpg')

gray_image = cv2.cvtColor(image, cv2.COLOR_BGR2GRAY)

plt.imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))  # Convert image to RGB for displaying
plt.title("Input Image")
plt.axis('off')

plt.imshow(gray_image, cmap='gray')
plt.title("Grayscale Image")
plt.axis('off')

edges = cv2.Canny(gray_image, 50, 150)

plt.imshow(edges, cmap='gray')
plt.title("Canny Edge Detector")
plt.axis('off')

lines = cv2.HoughLinesP(edges, 1, np.pi / 180, 100, minLineLength=50, maxLineGap=10)

for line in lines:
    x1, y1, x2, y2 = line[0]  # Unpacking the line coordinates
    cv2.line(image, (x1, y1), (x2, y2), (0, 255, 0), 2)  # Draw green lines with thickness of 2

plt.imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))  # Image with lines drawn
plt.title("Result of Hough Transform")
plt.axis('off')
```
## Output:
<img width="1372" height="516" alt="image" src="https://github.com/user-attachments/assets/8973ffc7-cd2e-4aac-920e-42fc83396e02" />
<img width="1370" height="523" alt="image" src="https://github.com/user-attachments/assets/41de0728-d4ce-4562-9f1a-cf51e9ed83e5" />
<img width="1367" height="532" alt="image" src="https://github.com/user-attachments/assets/1010ff19-c540-4c50-8f0a-6eb8a7389d11" />
<img width="1372" height="522" alt="image" src="https://github.com/user-attachments/assets/068fd3e5-48bb-4ec8-a888-06ddff99ecf8" />

## Result
The Hough Transform technique was implemented using OpenCV. The input image was converted into grayscale, and edges were detected using the Canny Edge Detector. The Probabilistic Hough Line Transform was applied, and the detected line coordinates were stored in the `lines` variable.

