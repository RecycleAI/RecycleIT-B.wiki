# 1 Introduction 

## 1.1 Purpose
Software Requirements describes all the functional and non-functional requirements. It contains functionality, interfaces, and, performance requirements of the software. Also, it contains quality attributes and design constraints of the software.

## 1.2 Scope
The scope of this document is as follows:<br/>
- **1.2.1** This document defines all of the software requirements arising from special characteristic of the project.
- **1.2.2** Will not describe any design or implementation details. These details will be described in the design phase of the project.
- **1.2.3** Will not impose additional constraints on the software.

## 1.3 Definitions

# 2 Overall description
## 2.1 Product perspective
- **2.1.1** **RecycleIT-B** is an independent software.
- **2.1.2** The software must be able to interact with the camera at the beginning of the line. it should be able to process different image formats.   
- **2.1.3** The software estimates the object's position and sends it to the robot at the end of the line. 

![](https://github.com/zohrehRezaei/RecycleIT-A/blob/patch-1/wiki_images/diagram.png)
## 2.2 User characteristics
- **2.2.1** The user of the software is a technical operator who monitors classification process by getting general reports.

## 2.3 Constraints
- **2.3.1** An Nvidia Jetson board Nano, 2GB RAM is available. 
## 2.4 Assumptions and dependencies

# 3 Specific requirements
## 3.1 External interface requirements
## 3.2 Functional requirements
- **3.2.1** Data need to be labeled because supervised models need labels; a statistical metric for evaluation is needed, and for measurement a tool, checks if the data are labeled correctly.
- **3.2.2** We need an automatic labeling tool; labeling manually is too time-consuming and expensive. also, we need a metric maybe a random manually check system.
- **3.2.3** Center point of each object needs to be predicted in a 2D position metric by a detection algorithm; the center points are necessary for kicking the wastes out of line.
- **3.2.4** Data augmentation is an important part of data handling, it helps us increase the amount of data and is needed to reduce the variance of the system. ( prevents overfitting)
- **3.2.5** An automated analyzing system is required for recognizing items our model is most confused about them and other plots for overall performance on the whole classes and each one.
- **3.2.6** on the classifier part of the system we need a particular monitor for detecting misclassification.
- **3.2.7** Pre-defined architectures should be recognized, based on the amount of data and processing capacity and we can use pre-trained versions of them or train them from scratch. 
## 3.3 Non-Functional requirements
## 3.4 Performance requirements
- **3.4.1** We want at least 95% accuracy for all types of classification.
- **3.4.2** It should also have at least 98% precision on PET type.
- **3.4.3** It should classify objects at least with the rate of 10 Hz.
## 3.5 Design constraints
## 3.6 Software system attributes
## 3.7 Other requirements
