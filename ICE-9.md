## [Link to source code](https://github.com/AvniM/Big-Data-Analytics/tree/master/ICE/ICE-9/source)

## Team Members:

Name: Avni Mehta, Class Id: 11

Name: (Trinadha) Raji Muppala, Class Id: 14

## Task 1:
Run the CNN model with AdamOptimizer and AdagradOptimizer with filters 32,64,1024 and 16,36,128

Report the accuracy. Show the tensorboard

## Input:
Project dataset: MS COCO data , interiors - bedroom, bathroom, kitchen, living . Converted the data to ubyte format

https://github.com/AvniM/Big-Data-Analytics/tree/master/Lab/Lab4/Source/JPG-PNG-to-MNIST-NN-Format-master

## Code:
Have used the same code provided in the use case.

Modified the filters to 16,36,128 - 89% for the project data

## Output:

Accuray with 32,64,1024 filters AdamOptimizer

![](https://github.com/AvniM/Big-Data-Analytics/blob/master/ICE/ICE-9/Documentation/Adamgrade_32.PNG)

Accuray with 16,36,128 filters AdamOptimizer

![](https://github.com/AvniM/Big-Data-Analytics/blob/master/ICE/ICE-9/Documentation/Adamgrade_16.PNG)


Accuray with 32,64,1024 filters AdagradOptimizer


![](https://github.com/AvniM/Big-Data-Analytics/blob/master/ICE/ICE-9/Documentation/Adagrade_32.PNG)

Accuray with 16,36,128 filters AdagradOptimizer

![](https://github.com/AvniM/Big-Data-Analytics/blob/master/ICE/ICE-9/Documentation/Adagrade_16.PNG)




Cross-Entropy:

![](https://github.com/AvniM/Big-Data-Analytics/blob/master/ICE/ICE-9/Documentation/tensorboard.PNG)



## Observation: 

CNN with 32,64,1024 with 500 Epoch got good accuracy for project data

![](https://github.com/AvniM/Big-Data-Analytics/blob/master/ICE/ICE-9/Documentation/matrix.PNG)

## Contritbution of Team Members:
100% for both since both team members completed the assignment individually.