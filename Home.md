# Welcome to the MIC wiki!

## Introduction

Medical image computing (MIC) is an interdisciplinary field at the intersection of computer science, information engineering, electrical engineering, physics, mathematics and medicine. This field develops computational and mathematical methods for solving problems pertaining to medical images and their use for biomedical research and clinical care. Within the MIC domain, there are three essential medial image analysis techniques, namely, medical image enhancement (MIE) and medical image segmentation (MIS).

## Downloads

3D Slicer download at <https://download.slicer.org/>

Sample data download at <https://github.com/george-chou/MIC/releases/tag/v1.1>

## User manual

### Medical Image Enhancement (MIE)

You are expected to program an image filtering algorithm with Python, which performs a convolution on the 3D volume MRHead.nrrd. The filters to be used, include the smoothing (already implemented in the code given), sharpening and edge detection filters. 

1.	Load data MRHead.nrrd to Slicer;

2.	Import the source code ‘MedicalImageEnhancement.py’ to Slicer. Then restart Slicer, and find this ‘Task A - MIE’ module in ‘Assignment’;

3.	Open source code ‘MedicalImageEnhancement.py’ and implement your solution. Some instructions and tips are provided in the source code;

4.	After modifying your code, save it and then click on the ‘Reload’ button to reload the module, so you don’t need to restart Slicer;

<div align=center><img width="605" src="https://github.com/george-chou/MIC/raw/master/.github/w1.PNG"/></div>

5.	Change the layout to displace Red Slice only. Superimpose the MRHead onto MRHead_filtered, and then change the opacity to see the difference between them.

<div align=center><img width="605" src="https://github.com/george-chou/MIC/raw/master/.github/w2.png"/></div>

### Medical Image Segmentation (MIS)

Region-growing algorithm can perform medical image segmentation task via delineating ROIs iteratively. 

1.	Load ‘MRBrainTumor.nrrd’ from the files provided. Use ’Editor’ module to draw a single dot in the slice which tumor has a clear boundary;

<div align=center><img width="605" src="https://github.com/george-chou/MIC/raw/master/.github/w3.png"/></div>

2.	Import the source code ‘MedicalImageSegmentation.py’ to Slicer. Then restart Slicer, and find this ‘Task B - MIS’ module in ‘Assignment’;

3.	Open source code ‘MedicalImageSegmentation.py’ and implement your solution. Some instructions and tips are provided in the source code;

4.	After modifying your code, save it and then click on the ‘Reload’ button to reload the module, so you don’t need to restart Slicer;

5.	Click ‘Apply’ to see the results. Tune the global and local parameters to find the best segmentation result.
