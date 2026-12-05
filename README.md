<H3>NAME : Priyadharshini G</H3>
<H3>REGISTER NO : 212224230209</H3>
<H1 ALIGN =CENTER>License Plate Detection using OpenCV and Haar Cascade Classifier
</H1>
<H3>Aim:</H3> 
To detect vehicle license plates from an input image using OpenCV and Haar Cascade Classifier and blur the detected license plate regions to maintain privacy.


<h3>Algorithm:</h3>

1.Import the required libraries such as OpenCV, Matplotlib and urllib.

2.Download the Haar Cascade XML file for Russian number plate detection.

3.Read the input vehicle image using cv2.imread().

4.Load the Haar Cascade classifier using cv2.CascadeClassifier().

5.Convert the input image into grayscale using cv2.cvtColor().

6.Detect license plates using detectMultiScale().

7.Copy the original image to preserve it.

8.Extract each detected license plate region using its coordinates.

9.Apply Gaussian Blur to the detected license plate regions.

10.Display the final image with blurred license plates.

11.Print the total number of license plates detected.




<H3>Program:</H3>

```

import cv2
import matplotlib.pyplot as plt
import urllib.request

xml_path = "haarcascade_russian_plate_number.xml"

url = "https://raw.githubusercontent.com/opencv/opencv/4.x/data/haarcascades/haarcascade_russian_plate_number.xml"

urllib.request.urlretrieve(url, xml_path)

img = cv2.imread("car_plate.jpg")

plate_cascade = cv2.CascadeClassifier(xml_path)

print("Image loaded:", img is not None)
print("Cascade loaded:", not plate_cascade.empty())

if img is not None and not plate_cascade.empty():

    gray = cv2.cvtColor(img, cv2.COLOR_BGR2GRAY)

    plates = plate_cascade.detectMultiScale(
        gray,
        scaleFactor=1.1,
        minNeighbors=4
    )

    result = img.copy()

    for (x, y, w, h) in plates:

        roi = result[y:y+h, x:x+w]

        result[y:y+h, x:x+w] = cv2.GaussianBlur(
            roi, (51, 51), 0
        )

    print("Total number plates detected:", len(plates))

    plt.figure(figsize=(10, 6))

    plt.imshow(cv2.cvtColor(result, cv2.COLOR_BGR2RGB))

    plt.title("Number Plate Detection and Blurring")

    plt.axis("off")

    plt.show()

```

<H3>Output</H3>

<img width="811" height="535" alt="image" src="https://github.com/user-attachments/assets/8ef36986-312e-448d-95b5-c4d18b2ddc86" />



<H3>Result:</H3>
Thus, the vehicle license plate detection was successfully performed using OpenCV and Haar Cascade Classifier.
