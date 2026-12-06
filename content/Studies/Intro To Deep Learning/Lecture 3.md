---
title: 3. Deep Computer Vision
draft:
  - "false"
publish: "true"
tags:
  - DeepLearning
  - Computer-vision
  - 
---

## What Computers See?

1. Images are numbers - a 3D matrix of numbers (3D - RGB).

**Tasks in Computer Vision**
1. **Regression** - O/P variable takes continuous value.
2. **Classification** 
	- O/P variable takes class label. 
	- Can produce probability of belonging to a particular task.

### Manual Feature Detection 

**Methods**
1. Domain knowledge
2. Define features
3. Detect features to classify


**The problems**
1. Viewpoint variation
2. Illumination condition
3. Scale variation
4. Deformation
5. Background clutter
6. Occlusion
7. Intra-class variation

## The Convolution Neural Network

1. Convolution: Apply filters to generate feature maps
2. Non-linearity: Often ReLU
3. Pooling: Downsampling operation on each feature maps