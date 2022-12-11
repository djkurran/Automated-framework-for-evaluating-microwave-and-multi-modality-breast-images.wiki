# Automated-framework-for-evaluating-microwave-and-multi-modality-breast images
***

## Abstract

The growing field of medical microwave imaging has resulted in numerous approaches to image reconstruction.  However, comparison and interpretation of results is challenging.  This is in part due to the variety of metrics used to analyze images, and the different approaches to extracting key quantities from images.  This also complicates comparison of results obtained by different groups, which is of interest given the development of standardized test phantoms.  The lack of a cohesive approach to image evaluation motivated our development of a framework for consistent analysis of microwave images, which is extended in this paper to tackle different types of images.  Specifically, an unsupervised machine learning approach to image segmentation is successfully applied to microwave tomography, radar and ultrasound prior images.  The segmented images are analyzed with a suite of metrics designed to compare sets of imaging results, or images to a known model.   Modifications required to enable analysis of 3D radar images, as well as multi-modality results, are highlighted.  Examples are presented to illustrate the power of this tool for analyzing radar images, and for comparing images created with multiple modalities and algorithms.   This flexible, quantitative tool for image analysis supports translation of microwave imaging to the clinic by providing a clear and consistent approach to evaluating image quality.

## Overview and take-home messages

![](https://github.com/djkurran/Automated-framework-for-evaluating-microwave-and-multi-modality-breast-images/blob/main/overview.png)

Figure 1. Overview of automated workflow for evaluating microwave and multi-modality breast images.

### Overview

An image analysis framework is comprised of an automated workflow for evaluating microwave and multi-modality breast images. It is applied to pairs of images: a test image and a reference image. The automated workflow compares the images and is summarized in figure 1. A suite of metrics used to compare the images are described in detail in section 1. The power of the automated approach and the utility of the metrics is demonstrated with a series of examples presented in sections 2 to 8. Each example provides the reference model, test model, results of applying the segmentation, and application of the appropriate metrics.

### Take-home messages

1.	Microwave imaging techniques, including a growing body of work in multi-modality imaging, require objective methods to evaluate and compare results.
2.	An unsupervised machine learning approach provides a consistent framework for analyzing multiple types of images, specifically extracting regions of interest corresponding to different tissue types.
3.	Application of a set of metrics to the analyzed images provides a cohesive approach to evaluating radar, microwave tomography, ultrasound and multi-modality images.
4.	The framework is freely available, allowing the research community to benchmark and compare their results.

### Introduction

***

An automated workflow has been developed where acquired images are processed to extract quantitative information about an experiment conducted by a researcher. Quantitative information is evaluated from individual regions or objects within the acquired images. An overview of the workflow is presented in Figure 1. In the segmentation part of the workflow, images are partitioned into regions dominated by a tissue type. The specific segmentation methodology implemented is dependent on the images that are being analyzed. A general overview of the process is provided in section 1, but these methods are discussed in more detail as each example is presented. A detailed analysis is carried out by applying metrics to the partitioned regions and is also presented in section 1. 

A number of examples are presented to demonstrate the application of the workflow to microwave tomography, microwave radar and ultrasound images. For the examples presented in sections 2-4, researchers conduct a series of numerical experiments to investigate the impact that a change to the reconstruction algorithm has on the image that is reconstructed. Accordingly, the workflow is used to measure and quantify changes to a reconstruction that arise due to the modification of the reconstruction algorithm. Both microwave radar and tomography images are segmented and analyzed.

The reconstruction algorithm is fixed in the examples presented in sections 5-6. Instead, experiments are carried out by perturbing a parameter implemented by the reconstruction operator. The segmentation methodologies and metrics are adapted for three-dimensional applications. Namely, the segmentation methodologies operate on a 3D space and partition the volume into objects. The examples presented demonstrate the use of the workflow to evaluate the impact that a change in a parameter used by the reconstruction operator has on a reconstructed volume. 

In sections 7-8, the workflow is applied to images reconstructed from numerical ultrasound reflection data. The aim of the reconstruction algorithm is to extract knowledge related to the breast’s internal structure from ultrasound reflection data, and to incorporate this prior structural information into the reconstruction algorithm implemented for microwave imaging. For this scenario, the workflow is used to evaluate the effectiveness of the reconstruction algorithm to identify the breast surface and the delineation of the dense tissue regions.

Finally, conclusions are presented in section 9.

# Table of Contents
***

[1. Description of metrics]( https://github.com/djkurran/Automated-framework-for-evaluating-microwave-and-multi-modality-breast-images/wiki/1.-Description-of-Metrics)

[2. Application to microwave tomography: Heterogeneously dense breast example]( https://github.com/djkurran/Automated-framework-for-evaluating-microwave-and-multi-modality-breast-images/wiki/2.-Application-to-microwave-tomography-:-Heterogeneously-dense-breast-example)

[3. Application to microwave radar images: Fatty breast example]( https://github.com/djkurran/Automated-framework-for-evaluating-microwave-and-multi-modality-breast-images/wiki/3.-Application-to-microwave-radar-images:-Fatty-breast-example)

[4. Application to microwave radar images: Dense breast example]( https://github.com/djkurran/Automated-framework-for-evaluating-microwave-and-multi-modality-breast-images/wiki/4.-Application-to-microwave-radar-images:-Dense-breast-example)

[5. Application to 3D microwave radar images: Measuring changes within a reconstruction (Case 1)]( https://github.com/djkurran/Automated-framework-for-evaluating-microwave-and-multi-modality-breast-images/wiki/5.-Application-to-3D-microwave-radar-images:-Measuring-changes-within-a-reconstruction-(Case-1))

[6. Application to 3D microwave radar images: Measuring changes within a reconstruction (Case 2)]( https://github.com/djkurran/Automated-framework-for-evaluating-microwave-and-multi-modality-breast-images/wiki/6.-Application-to-3D-microwave-radar-images:-Measuring-changes-within-reconstructions-(Case-2))

[7. Application to ultrasound images: Fatty breast example]( https://github.com/djkurran/Automated-framework-for-evaluating-microwave-and-multi-modality-breast-images/wiki/7.-Application-to-ultrasound-images:-Fatty-breast-example)

[8. Application to ultrasound images: Dense breast example]( https://github.com/djkurran/Automated-framework-for-evaluating-microwave-and-multi-modality-breast-images/wiki/8.-Application-to-ultrasound-images:-Dense-breast-example)

[9. References]( https://github.com/djkurran/Automated-framework-for-evaluating-microwave-and-multi-modality-breast-images/wiki/9.-References)

