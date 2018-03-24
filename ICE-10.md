## [Link to source code](https://github.com/AvniM/Big-Data-Analytics/tree/master/ICE/ICE-10/Source)

## Team Members:

Name: Avni Mehta, Class Id: 11

Name: (Trinadha) Raji Muppala, Class Id: 14

## Task 1:
Train the given dataset for 100 and 200 iterations using the inception model. Provide Tensor Board visualizations report the accuracy.

## Input:
Dataset of flowers with 3 classes: sunflower, roses, and tulips.


## Code:
We have used the same code provided in the use case. We retrained only the last layer of the GoogleNet with the dataset keeping the initial layers untouched to classify whether our test image is a sunflower, rose, or tulip with scores.

Modified the training steps to 100.
![](https://github.com/AvniM/Big-Data-Analytics/blob/master/ICE/ICE-10/Documentation/code.PNG)

## Output:

Accuracy with 100 training steps:

![](https://github.com/AvniM/Big-Data-Analytics/blob/master/ICE/ICE-10/Documentation/retrain100.PNG)

Classification result with 100 training steps:

![](https://github.com/AvniM/Big-Data-Analytics/blob/master/ICE/ICE-10/Documentation/label100.PNG)

Accuracy with 200 training steps:

![](https://github.com/AvniM/Big-Data-Analytics/blob/master/ICE/ICE-10/Documentation/retrain200.PNG)

Classification result with 200 training steps:

![](https://github.com/AvniM/Big-Data-Analytics/blob/master/ICE/ICE-10/Documentation/label200.PNG)

Tensor board graph:

![](https://github.com/AvniM/Big-Data-Analytics/blob/master/ICE/ICE-10/Documentation/graph.PNG)

Tensor board summary:

![](https://github.com/AvniM/Big-Data-Analytics/blob/master/ICE/ICE-10/Documentation/tf.PNG)

Tensor board distribution:

![](https://github.com/AvniM/Big-Data-Analytics/blob/master/ICE/ICE-10/Documentation/dist.PNG)



## Observation: 

The test image is identified correctly as rose with the highest score in both cases.

![](https://github.com/AvniM/Big-Data-Analytics/blob/master/ICE/ICE-10/Documentation/Capture.PNG)

## Contritbution of Team Members:
100% for both since both team members completed the assignment individually.