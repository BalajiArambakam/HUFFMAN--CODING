# Implementation of Opening and Closing

## Aim

To implement morphological opening and closing operations on an image using Python and OpenCV.

## Software Required

1. Anaconda - Python 3.7
2. OpenCV
3. NumPy
4. Matplotlib

## Algorithm:

### Step1:
Import the required Python libraries such as OpenCV, NumPy and Matplotlib.

### Step2:
Create a blank image of size 500 × 500 using NumPy.

### Step3:
Add the text "Balaji Arambakam" to the image using the `cv2.putText()` function.

### Step4:
Create a 3 × 3 structuring element (kernel) using `np.ones()`.

### Step5:
Apply the Opening operation using `cv2.morphologyEx()` with `cv2.MORPH_OPEN`. Opening performs erosion followed by dilation.

### Step6:
Apply the Closing operation using `cv2.morphologyEx()` with `cv2.MORPH_CLOSE`. Closing performs dilation followed by erosion.

### Step7:
Display the original image, opening operation and closing operation using Matplotlib.

## Program:

```python
import cv2
import numpy as np
import matplotlib.pyplot as plt

image = np.zeros((500, 500, 3), dtype=np.uint8)

font = cv2.FONT_HERSHEY_SIMPLEX
cv2.putText(image, 'Balaji Arambakam', (100, 250), font, 1, (255, 255, 255), 2, cv2.LINE_AA)

kernel = np.ones((3, 3), np.uint8)

plt.imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))
plt.title("Input Image with Text")
plt.axis('off')

opened_image = cv2.morphologyEx(image, cv2.MORPH_OPEN, kernel)

plt.imshow(cv2.cvtColor(opened_image, cv2.COLOR_BGR2RGB))
plt.title("Opening Operation")
plt.axis('off')

closed_image = cv2.morphologyEx(image, cv2.MORPH_CLOSE, kernel)

plt.figure(figsize=(6, 6))
plt.imshow(cv2.cvtColor(closed_image, cv2.COLOR_BGR2RGB))
plt.title("Closing Operation")
plt.axis("off")
plt.show()
```

## Output:

### Input Image with Text

### Opening Operation

### Closing Operation

## Result

Thus, the morphological opening and closing operations were successfully implemented on an image using Python programming and OpenCV.
