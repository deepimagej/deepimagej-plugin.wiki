# 📚 Example Usage and Tutorials

## Introduction

The DeepImageJ case studies repository contains various examples demonstrating how to use DeepImageJ for different bioimage analysis tasks. These case studies illustrate the application of deep learning models for image-to-image translation, nuclei segmentation, and integration with the BioImage Model Zoo. Each example includes scripts, macros, and detailed instructions to replicate the workflows. More details can be found in [this article](https://dx.doi.org/https://doi.org/10.1101/2024.01.12.575015).

## Case Study 1: Pipeline for Integrated Image-to-Image Translation and Nuclei Segmentation
### Details
- **Description**: This case study demonstrates the use of deepImageJ for performing image-to-image translation from actin to DAPI images, followed by nuclei segmentation using the StarDist model. The pipeline is then integrated into a macro for batch processing demonstrating the ability of deepImageJ to run several models in a simple macro script.
- **Files**:
  - [prepare_dataset.py](https://github.com/deepimagej/case-studies/blob/main/CS1_I2I_Nuclei_Seg/prepare_dataset.py): Script for preparing the dataset for image-to-image translation and segmentation.
  - [StarDist_Postprocess_macro_CS1.ijm](CS1_I2I_Nuclei_Seg/Pix2Pix_and_StarDist_Macro_CS1.ijm): ImageJ Macro for StarDist post-processing in Case Study 1.
- **Notebooks**: [Pix2Pix](https://colab.research.google.com/github/HenriquesLab/ZeroCostDL4Mic/blob/master/Colab_notebooks/pix2pix_ZeroCostDL4Mic.ipynb) and [StarDist 2D](https://colab.research.google.com/github/HenriquesLab/ZeroCostDL4Mic/blob/master/Colab_notebooks/StarDist_2D_ZeroCostDL4Mic.ipynb) from ZeroCostDL4Mic.
- **Dataset**: [Pix2Pix, Lifeact-RFP actin stain images](https://doi.org/10.5281/zenodo.3941889) and [StarDist, sir-DNA dapi stain images](https://doi.org/10.5281/zenodo.3715492)
- **Models**: [Pix2Pix for Image Translation from Lifeact-RFP to sir-DNA](https://zenodo.org/records/10405149) and [StarDist Model for Nuclei Segmentation in Synthetic Lifeact-RFP](https://zenodo.org/records/10406307)

### Step by Step Guide

#### Fine-Tuning Pix2Pix and StarDist

To fine-tune the models for your specific data, follow these steps:

1. **Download Datasets**:
   - Obtain the two datasets required for this case study. If using Google Colab, upload these datasets to Google Drive. If fine-tuning locally, ensure the datasets are accessible on your local drive.

2. **Fine-Tune Pix2Pix**:
   - Use the [ZeroCostDL4Mic notebook for Pix2Pix](https://github.com/ZeroCostDL4Mic) to fine-tune the Pix2Pix model for 200 epochs with default parameters.
   - Training parameters:
     - **Batch size**: 1
     - **Loss function**: Vanilla Generative Adversarial Network (GAN)
     - **Patch size**: 512 × 512
     - **Initial learning rate**: 2e-4
     - **Data augmentation**: None
   - The Pix2Pix model is exported using PyTorch 2.0.1.

3. **Fine-Tune StarDist**:
   - Use the [ZeroCostDL4Mic notebook for StarDist](https://github.com/ZeroCostDL4Mic) to fine-tune the StarDist model for 100 epochs.
   - Training parameters:
     - **Dataset**: 45 paired image patches (1024 × 1024)
     - **Patch size**: 1024 × 1024
     - **Batch size**: 2
     - **Initial learning rate**: 3e-4
     - **Data augmentation**: None
   - The StarDist model is exported using TensorFlow 2.14.

4. **Export Models**:
   - Ensure both fine-tuned models are exported in the BioImage Model Zoo format. Pay careful attention to the exporting and packaging requirements, including metadata.

#### Pix2Pix and StarDist with DeepImageJ

Once the models are exported, follow these steps to install and use them in DeepImageJ:

1. **Install Models in DeepImageJ**:
   - Open Fiji and navigate to `Plugins > DeepImageJ > DeepImageJ Install Model`.
   - Move to the `Private Model` tab, select `From ZIP file`, and add the path to your model zip file one by one.

2. **Run the Macro**:
   - Use the macro provided [here](https://github.com/deepimagej/case-studies/blob/main/CS1_I2I_Nuclei_Seg/Pix2Pix_and_StarDist_Macro_CS1.ijm).
   - Modify the paths for the input and output folders in the macro to match your directories.
   - The macro workflow includes:
     1. Running the fine-tuned Pix2Pix model through DeepImageJ to perform image translation from actin to DAPI images.
     2. Running the fine-tuned StarDist model on the synthetic DAPI images.
     3. Performing StarDist post-processing steps.

3. **Output**:
   - You will obtain a folder with the masks of your input images. If using the same data, expect five masks corresponding to the five time points.

#### TrackMate

To conclude this use case, you can use TrackMate for tracking and data visualization:

1. **Load Time Points**:
   - Load the final five masks into TrackMate.

2. **Perform Tracking**:
   - Follow the default options and documentation in TrackMate to perform the tracking analysis.
   - Refer to the [TrackMate documentation](https://imagej.net/plugins/trackmate/) for detailed instructions.

By following these steps, you will successfully fine-tune and apply Pix2Pix and StarDist models using DeepImageJ, and perform tracking analysis with TrackMate.

## Case Study 2: Comprehensive 3D Nuclei Segmentation with deepImageJ
### Details
- **Description**: In this case study, deepImageJ is utilized for detailed 3D nuclei segmentation, showcasing its capability in handling complex volumetric data. The pipeline involves the generation of ground truth data, followed by the use of StarDist for nuclei segmentation. The pipeline is then integrated into a macro for batch processing.
- **Files**:
  - [Generated_GT.py](https://github.com/deepimagej/case-studies/blob/main/CS2_3D_Nuclei_Seg/Generate_GT.py): Script for generating ground truth data for 3D nuclei segmentation. 
  - [Mount_stardist_dataset.py](https://github.com/deepimagej/case-studies/blob/main/CS2_3D_Nuclei_Seg/mount_stardist_dataset.py): Script for setting up the StarDist dataset for 3D segmentation.
  - [StarDist_postprocess_macro_cs2.ijm](https://github.com/deepimagej/case-studies/blob/main/CS2_3D_Nuclei_Seg/StarDist_PostProcess_Macro_CS2.ijm): ImageJ Macro for StarDist post-processing in Case Study 2.
- **Notebooks**: [StarDist 2D](https://colab.research.google.com/github/HenriquesLab/ZeroCostDL4Mic/blob/master/Colab_notebooks/StarDist_2D_ZeroCostDL4Mic.ipynb)
- **Dataset**: Developing Tribolium Castaneum Embryo from [Cell Tracking Challenge](http://celltrackingchallenge.net/3d-datasets/)
- **Model**: [StarDist Model for Developing Tribolium Castaneum Embryo](https://zenodo.org/records/10406344)

### Step by Step

## Case Study 3: Segmentation of Arabidopsis Apical Stem Cells and Integration with the BioImage Model Zoo in deepImageJ
### Details
- **Description**: This case study involves the segmentation of Arabidopsis apical stem cells and demonstrates the integration with the BioImage Model Zoo using deepImageJ.
- **Dataset**: [Research data supporting Cell size and growth regulation in the Arabidopsis thaliana apical stem cell niche](https://www.repository.cam.ac.uk/items/f7cdcf20-e8ca-4cf5-b7ab-90350a8d00b2)
- **Models**: [3D Unet Arabidopsis Apical Stem Cells](https://zenodo.org/records/7768142) with `emotional-cricket` ID for the [BioImage Model Zoo](bioimage.io)

### Step by Step
