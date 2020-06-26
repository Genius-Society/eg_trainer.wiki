# Welcome to the MIC wiki!

## Introduction

Medical image computing (MIC) is an interdisciplinary field at the intersection of computer science, information engineering, electrical engineering, physics, mathematics, and medicine. This field develops computational and mathematical methods for solving medical images' problems and their use for biomedical research and clinical care. Within the MIC domain, there are three essential medical image analysis techniques: medical image enhancement (MIE) and medical image segmentation (MIS).

## Downloads

3D Slicer download at <https://download.slicer.org/>

Sample data download at <https://github.com/george-chou/MIC/releases/tag/v1.1>

## Usage

### MIE

You are expected to program an image filtering algorithm with Python, which performs a convolution on the 3D volume _MRHead.nrrd_. The filters to be used, including the smoothing, sharpening, and edge detection filters. 

1.	Load data _MRHead.nrrd_ to Slicer;

2.	Import the source code _MedicalImageEnhancement.py_ to Slicer. Then restart Slicer, and find this _Task A - MIE_ module in _Assignment_;

3.	Open source code _MedicalImageEnhancement.py_;

4.	After modifying your code, save it and then click on the _Reload_ button to reload the module, so you don’t need to restart Slicer;

<div align=center><img width="605" src="https://github.com/george-chou/MIC/raw/master/.github/w1.PNG"/></div>

5.	Change the layout to displace Red Slice only. Superimpose the MRHead onto MRHead_filtered, and then change the opacity to see the difference between them.

<div align=center><img width="605" src="https://github.com/george-chou/MIC/raw/master/.github/w2.png"/></div>

### MIS

Region-growing algorithm can perform medical image segmentation task via delineating ROIs iteratively. 

1.	Load _MRBrainTumor.nrrd_ from the files provided. Use _Editor_ module to draw a single dot in the slice which tumor has a clear boundary;

<div align=center><img width="605" src="https://github.com/george-chou/MIC/raw/master/.github/w3.png"/></div>

2.	Import the source code _MedicalImageSegmentation.py_ to Slicer. Then restart Slicer, and find this _Task B - MIS_ module in _Assignment_;

3.	Open source code _MedicalImageSegmentation.py_;

4.	After modifying your code, save it and then click on the _Reload_ button to reload the module, so you don’t need to restart Slicer;

5.	Click _Apply_ to see the results. Tune the global and local parameters to find the best segmentation result.
