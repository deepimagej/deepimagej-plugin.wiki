# 📚 Example Usage and Tutorials

## Introduction

The DeepImageJ case studies repository contains various examples demonstrating how to use DeepImageJ for different bioimage analysis tasks. These case studies illustrate the application of deep learning models for image-to-image translation, nuclei segmentation, and integration with the BioImage Model Zoo. Each example includes scripts, macros, and detailed instructions to replicate the workflows.

## Case Study 1: Pipeline for Integrated Image-to-Image Translation and Nuclei Segmentation
### Details
- **Description**: This case study demonstrates the use of deepImageJ for performing image-to-image translation from actin to DAPI images, followed by nuclei segmentation using the StarDist model. The pipeline is then integrated into a macro for batch processing.
- **Files**:
  - [prepare_dataset.py](https://github.com/deepimagej/case-studies/blob/main/CS1_I2I_Nuclei_Seg/prepare_dataset.py): Script for preparing the dataset for image-to-image translation and segmentation.
  - [StarDist_Postprocess_macro_CS1.ijm](https://github.com/deepimagej/case-studies/blob/main/CS1_I2I_Nuclei_Seg/StarDist_Postprocess_Macro_CS1.ijm): ImageJ Macro for StarDist post-processing in Case Study 1.
- **Notebooks**: [Pix2Pix](https://colab.research.google.com/github/HenriquesLab/ZeroCostDL4Mic/blob/master/Colab_notebooks/pix2pix_ZeroCostDL4Mic.ipynb) and [StarDist 2D](https://colab.research.google.com/github/HenriquesLab/ZeroCostDL4Mic/blob/master/Colab_notebooks/StarDist_2D_ZeroCostDL4Mic.ipynb) from ZeroCostDL4Mic.
- **Dataset**: [Pix2Pix, Lifeact-RFP actin stain images](https://doi.org/10.5281/zenodo.3941889) and [StarDist, sir-DNA dapi stain images](https://doi.org/10.5281/zenodo.3715492)
- **Models**: [Pix2Pix for Image Translation from Lifeact-RFP to sir-DNA](https://zenodo.org/records/10405149) and [StarDist Model for Nuclei Segmentation in Synthetic Lifeact-RFP](https://zenodo.org/records/10406307)

### Step by Step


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
