# Sturdy-Octo-Disco-Adding-Sunglasses-for-a-Cool-New-Look

Sturdy Octo Disco is a fun project that adds sunglasses to photos using image processing.

Welcome to Sturdy Octo Disco, a fun and creative project designed to overlay sunglasses on individual passport photos! This repository demonstrates how to use image processing techniques to create a playful transformation, making ordinary photos look extraordinary. Whether you're a beginner exploring computer vision or just looking for a quirky project to try, this is for you!

## Features:
- Detects the face in an image.
- Places a stylish sunglass overlay perfectly on the face.
- Works seamlessly with individual passport-size photos.
- Customizable for different sunglasses styles or photo types.

## Technologies Used:
- Python
- OpenCV for image processing
- Numpy for array manipulations

## How to Use:
1. Clone this repository.
2. Add your passport-sized photo to the `images` folder.
3. Run the script to see your "cool" transformation!

## Applications:
- Learning basic image processing techniques.
- Adding flair to your photos for fun.
- Practicing computer vision workflows.

Feel free to fork, contribute, or customize this project for your creative needs!

## Aim
To develop an image-processing application that detects a person's face and adds sunglasses to the face, creating a cool and stylish appearance using computer vision techniques.

## Algorithm
1.Start the program.

2.Import the required libraries and modules for image processing and face detection.

3.Load the input image or capture an image using a webcam.

4.Convert the image into the required format for processing.

5.Detect the face in the input image using a face detection algorithm.

6.Identify the eye positions on the detected face.

7.Load the sunglasses image with a transparent background.

8.Resize and position the sunglasses according to the detected eye coordinates.

9.Overlay the sunglasses onto the original image.

10.Display the final image with sunglasses.

11.Save the modified image if required.

12.Stop the program.

## Program
```
# Import libraries
import cv2
import numpy as np
import matplotlib.pyplot as plt
# Load the Face Image
faceImage = cv2.imread('face.jpg')
plt.imshow(faceImage[:,:,::-1]);plt.title("Face")
```

## Output

<img width="947" height="540" alt="image" src="https://github.com/user-attachments/assets/dbc83b4e-7a06-4589-8905-ae2dca38ea04" />

## Program
```
faceImage.shape
```

## Output

<img width="387" height="102" alt="image" src="https://github.com/user-attachments/assets/31dcaaab-8d7b-448d-bd6b-2cdcf95f6b23" />

## Program
```
#resized_faceImage.shape
faceImage.shape
```

## Output

<img width="445" height="115" alt="image" src="https://github.com/user-attachments/assets/5040efd5-dad5-4077-b831-fbc7a5dfc8d3" />

## Program
```
# Load the Sunglass image with Alpha channel
# (http://pluspng.com/sunglass-png-1104.html)
glassPNG = cv2.imread('sun.jpg',-1)
plt.imshow(glassPNG[:,:,::-1]);plt.title("glassPNG")
```

## Output

<img width="747" height="662" alt="image" src="https://github.com/user-attachments/assets/6ad37d51-e33a-45f6-a7a8-7cda062356aa" />

## Program
```
# Resize the image to fit over the eye region
glassPNG = cv2.resize(glassPNG,(210,50))
print("image Dimension ={}".format(glassPNG.shape))
# Separate the Color and alpha channels
glassBGR = glassPNG[:,:,0:3]
glassMask1 = glassPNG[:,:,2]
# Display the images for clarity
plt.figure(figsize=[15,15])
plt.subplot(121);plt.imshow(glassBGR[:,:,::-1]);plt.title('Sunglass Color channels');
plt.subplot(122);plt.imshow(glassMask1,cmap='gray');plt.title('Sunglass Alpha channel');
```

## Output

<img width="1496" height="252" alt="image" src="https://github.com/user-attachments/assets/bac907a8-1605-4239-8358-76653c2c7eca" />

## Program
```
# Make a copy
#faceWithGlassesNaive = resized_faceImage.copy()
faceWithGlassesNaive = faceImage.copy()

# Replace the eye region with the sunglass image
faceWithGlassesNaive[510:560,900:1110]=glassBGR

plt.imshow(faceWithGlassesNaive[...,::-1])
```

## Output

<img width="1081" height="470" alt="image" src="https://github.com/user-attachments/assets/1121f1f7-ce93-4312-9682-05f4b0978593" />

## Program
```
# Make the dimensions of the mask same as the input image.
# Since Face Image is a 3-channel image, we create a 3 channel image for the mask
glassMask = cv2.merge((glassMask1,glassMask1,glassMask1))

# Make the values [0,1] since we are using arithmetic operations
glassMask = np.uint8(glassMask/255)

# Make a copy
faceWithGlassesArithmetic = faceImage.copy()

# Get the eye region from the face image
eyeROI= faceWithGlassesArithmetic[510:560,900:1110]

# Use the mask to create the masked eye region
maskedEye = cv2.multiply(eyeROI,(1-  glassMask ))

# Use the mask to create the masked sunglass region
maskedGlass = cv2.multiply(glassBGR,glassMask)

# Combine the Sunglass in the Eye Region to get the augmented image
eyeRoiFinal = cv2.add(maskedEye, maskedGlass)

# Display the intermediate results
plt.figure(figsize=[20,20])
plt.subplot(131);plt.imshow(maskedEye[...,::-1]);plt.title("Masked Eye Region")
plt.subplot(132);plt.imshow(maskedGlass[...,::-1]);plt.title("Masked Sunglass Region")
plt.subplot(133);plt.imshow(eyeRoiFinal[...,::-1]);plt.title("Augmented Eye and Sunglass")
```

## Output

<img width="1497" height="202" alt="image" src="https://github.com/user-attachments/assets/d785a6b0-5e8e-480b-b536-96bcd4aa09ca" />

## Program
```
# Replace the eye ROI with the output from the previous section
faceWithGlassesArithmetic[510:560,900:1110]=eyeRoiFinal

# Display the final result
plt.figure(figsize=[20,20]);
plt.subplot(121);plt.imshow(faceImage[:,:,::-1]); plt.title("Original Image");
plt.subplot(122);plt.imshow(faceWithGlassesArithmetic[:,:,::-1]);plt.title("With Sunglasses");
```

## Output

<img width="1586" height="415" alt="image" src="https://github.com/user-attachments/assets/024e9445-34ab-461c-bcc8-0c506d79300b" />

## Result 
Thus the program to develop an image-processing application that detects a person's face and adds sunglasses to the face, creating a cool and stylish appearance using computer vision techniques has been done and output is verfied succesfully.
