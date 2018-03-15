## [Link to source code](https://github.com/AvniM/Big-Data-Analytics/tree/master/Lab/Lab4/Source)

## Team Members:

Name: Avni Mehta, Class Id: 11
Name: (Trinadha) Raji Muppala, Class Id: 14

## Task 1 Objective:
Implement Linear Regression for project Dataset. Plot training cost using matplotlib in python. Perform cross-validation (optional)

## Input:
The dataset for our project is MS COCO dataset. COCO is a large-scale object detection and segment detection dataset. We have picked interior domain. The categories in this domain is kitchen, bathroom, bedroom, living room. For linear regression, we use only two categories: kitchen and bedroom.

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
**Explanation:**
•	The code for linear regression has been partly adapted from [blog](http://www.xiaoliangbai.com/2017/02/01/tensorflow-applying-linear-regression-on-mnist-dataset) for applying linear regression for MNIST dataset.
•	We read the dataset using tensorflow input_data library.
•	The hyperparameters set are learning rate = 0.01, batch_size = 30, n_epochs = 50
![](https://github.com/AvniM/Big-Data-Analytics/blob/master/Lab/Lab4/Documentation/linearcode1.PNG)

•	The training is performed and training cost is calculated. The training cost is plotted on the graph using matplotlib.

![](https://github.com/AvniM/Big-Data-Analytics/blob/master/Lab/Lab4/Documentation/linearcode2.PNG) 


## Output:
Training cost printed per epoch. For 1st epoch, the cost was 0.9, while for the 50th epoch the cost is 0.01. This model is good for the given data.
![](https://github.com/AvniM/Big-Data-Analytics/blob/master/Lab/Lab4/Documentation/linearconsole1.PNG)  
![](https://github.com/AvniM/Big-Data-Analytics/blob/master/Lab/Lab4/Documentation/linearconsole2.PNG)  
 
**Plot for training cost**
![](https://github.com/AvniM/Big-Data-Analytics/blob/master/Lab/Lab4/Documentation/linearTrainCostPlot.PNG)

## Task 2 Objective: 
Implement Softmax classification for the project dataset. Report accuracy. Show visualizations on Tensorboard.

## Input:
The dataset for our project is MS COCO dataset. COCO is a large-scale object detection and segment detection dataset. We have picked interior domain. The categories in this domain is kitchen, bathroom, bedroom, living room. For Softmax classification, we use all four categories. The train-test split is 90-10.

The accuracy for image classification has to be compared with Spark, Clarifai API and Softmax. We have limited our number of train images per class to 50, because our system throws memory error while running Random Forest on Spark and Clarifai API. In order to make a fair comparison, we have used the same data set for all three models.

## Code: 
a. Reading the project dataset using MNIST library methods. Setting the hyperparameters
b. Creating placeholders for data and variables for weights and bias. Evaluating the score using y = Wx + b. Cross entropy is used with Softmax. 
c. Saving the summaries for visualization 
![](https://github.com/AvniM/Big-Data-Analytics/blob/master/Lab/Lab4/Documentation/softmaxcode1.PNG)
 
d. Training the model in batches. Testing the model based on accuracy. 
![](https://github.com/AvniM/Big-Data-Analytics/blob/master/Lab/Lab4/Documentation/softmaxcode2.PNG)
 
 
## Output:
**Output Observation:**
We have achieved a low accuracy of 40% for this classifier. This is because of the following reasons:
a.	Very small dataset (50 train images per class)
b.	Image size reduced to 28x28 pixel and color changed to black and white. This caused lot of information loss from the data.
c.	Even though we are doing deep learning, Softmax is not the best classifier for image classification. A deep network with CNN layers would produce a much higher accuracy for the same data.
d.	We have increased the no of epochs to 10000 which gave us 40% accuracy. For 1000-5000 epochs we had lower 33.33% accuracy.
![](https://github.com/AvniM/Big-Data-Analytics/blob/master/Lab/Lab4/Documentation/softmaxconsole.PNG)

**Tensorboard Visualization:**
We have the following visualization:

Cross Entropy: The cross entropy has decreased very slowly from approx. 2.05 in first epoch to approx. 1.60 in the 10000th epoch. 
![](https://github.com/AvniM/Big-Data-Analytics/blob/master/Lab/Lab4/Documentation/softmaxce.PNG)

Graph: The graph visualization helps to understand the complicated tensorflow computation.
![](https://github.com/AvniM/Big-Data-Analytics/blob/master/Lab/Lab4/Documentation/softmaxgraph.PNG)

Histogram: The histogram shows how the distribution of tensors like weight, bias, cross_entropy has changed over time.
![](https://github.com/AvniM/Big-Data-Analytics/blob/master/Lab/Lab4/Documentation/softmaxhistogram.PNG)

## Contritbution of Team Members:
100% for both since both team members completed the assignment individually.