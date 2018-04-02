## [Link to source code](https://github.com/AvniM/Big-Data-Analytics/tree/master/Lab/Lab5/source)

## Team Members:

Name: Avni Mehta, Class Id: 11
Name: (Trinadha) Raji Muppala, Class Id: 14

##  Objective:

Compare the accuracy of the Image classification using CNN and Inception model for VQA interiors data (bathroom, bedroom, living, kitchen). Using FLASK build website for object detection.

## Input:

MS Coco data for interiors (bathroom, bedroom, living, kitchen). Training data for 50 images and testing data 5 images for each category
In order to perform CNN on our project dataset, we had to perform the following pre-processing steps: 


## Data Pre-processing:
**Explanation**:
In order to perform the Linear Regression and Softmax on our project dataset, we had to perform the following pre-processing steps:
•	Resize all the training and test images to 28x28 pixels.
![](https://github.com/AvniM/Big-Data-Analytics/blob/master/Lab/Lab4/Documentation/resize.PNG)

•	Change the image colour from RGB to black and white.
![](https://github.com/AvniM/Big-Data-Analytics/blob/master/Lab/Lab4/Documentation/convertmnistcode1.PNG)

•	Convert the resized images to MNIST format. [Reference](https://github.com/gskielian/JPG-PNG-to-MNIST-NN-Format) 

**Output is**:

![](https://github.com/AvniM/Big-Data-Analytics/blob/master/Lab/Lab4/Documentation/convertoutput.PNG)

## Code:

CNN model with 2 hidden layers active map size 16, 36 output layer 128 

![](https://github.com/AvniM/Big-Data-Analytics/blob/master/Lab/Lab5/Documentation/cnn_code1.PNG) 
![](https://github.com/AvniM/Big-Data-Analytics/blob/master/Lab/Lab5/Documentation/cnn_code2.PNG) 
![](https://github.com/AvniM/Big-Data-Analytics/blob/master/Lab/Lab5/Documentation/cnn_code3.PNG)

Inception model Code:

![](https://github.com/AvniM/Big-Data-Analytics/blob/master/Lab/Lab5/Documentation/inception_1.PNG) 
![](https://github.com/AvniM/Big-Data-Analytics/blob/master/Lab/Lab5/Documentation/inception_2.PNG) 

FLASK code

![](https://github.com/AvniM/Big-Data-Analytics/blob/master/Lab/Lab5/Documentation/flask_1.PNG) 
![](https://github.com/AvniM/Big-Data-Analytics/blob/master/Lab/Lab5/Documentation/flask_2.PNG) 

Index.html

![](https://github.com/AvniM/Big-Data-Analytics/blob/master/Lab/Lab5/Documentation/index_html.PNG) 
