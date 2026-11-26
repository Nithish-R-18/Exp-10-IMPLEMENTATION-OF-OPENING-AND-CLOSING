## Exp.No:10-IMPLEMENTATION OF OPENING AND CLOSING
## Name : NITHISH R
## Reg No : 212225230202

## Aim
To implement Opening and Closing using Python and OpenCV.

## Software Required
1. Anaconda - Python 3.7
2. OpenCV

## Algorithm:

### Step1:
Import the necessary packages


### Step2:
Create the Text using cv2.putText

### Step3:
Create the structuring element

### Step4:
Use Opening operation

### Step5:
Use Closing Operation

 
## Program:
```python
import cv2
import numpy as np
import matplotlib.pyplot as plt

# Create a blank image
image = np.zeros((500, 500, 3), dtype=np.uint8)

# Add text on the image using cv2.putText
font = cv2.FONT_HERSHEY_SIMPLEX
cv2.putText(image, 'NITHISH R', (100, 250), font, 1, (255, 255, 255), 2, cv2.LINE_AA)

# Create a simple square kernel (3x3)
kernel = np.ones((3, 3), np.uint8)

# Display the input image
plt.imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))  # Convert BGR to RGB for displaying
plt.title("Input Image with Text")
plt.axis('off')

# Opening is erosion followed by dilation
opened_image = cv2.morphologyEx(image, cv2.MORPH_OPEN, kernel)

# Display the result of Opening
plt.imshow(cv2.cvtColor(opened_image, cv2.COLOR_BGR2RGB))  # Convert BGR to RGB
plt.title("Opening Operation")
plt.axis('off')

# Closing is dilation followed by erosion
closed_image = cv2.morphologyEx(image, cv2.MORPH_CLOSE, kernel)

# Display the result of Closing
plt.imshow(cv2.cvtColor(closed_image, cv2.COLOR_BGR2RGB))  # Convert BGR to RGB
plt.title("Closing Operation")
plt.axis('off')

```

## Output:

Input Image with Text

<img width="485" height="507" alt="Screenshot 2026-11-26 225607" src="https://github.com/user-attachments/assets/8760a5dd-aec3-4cd4-843e-b96383b24e07" />

Opening Operation

<img width="507" height="515" alt="Screenshot 2026-11-26 225615" src="https://github.com/user-attachments/assets/f63128f3-48ee-45e8-b7d5-836665f616ed" />

Closing Operation

<img width="490" height="506" alt="Screenshot 2026-11-26 225623" src="https://github.com/user-attachments/assets/4e6b021b-8e45-43ed-8466-869a859ac35d" />


## Result:

Thus the Opening and Closing operation is used in the image using python and OpenCV.




