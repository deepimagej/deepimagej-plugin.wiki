<img src="https://github.com/deepimagej/deepimagej.github.io/raw/master/images/icon.png" align="right" width="250"/>

# DeepImageJ: the ImageJ plugin to run deep-learning models

![GitHub All Releases](https://img.shields.io/github/downloads/deepimagej/deepimagej-plugin/total?color=red)
[![GitHub release (latest SemVer)](https://img.shields.io/github/v/release/deepimagej/deepimagej-plugin)](https://github.com/deepimagej/deepimagej-plugin/releases)
[![GitHub](https://img.shields.io/github/license/deepimagej/deepimagej-plugin)](https://raw.githubusercontent.com/deepimagej/deepimagej-plugin/master/LICENSE)

DeepImageJ is a user-friendly environment that enables the use of a variety of pre-trained deep learning models in ImageJ. It bridges the gap between deep learning and standard life-science applications. DeepImageJ provides different plugins to guide ImageJ users while using trained deep learning models for their image analysis. Through DeepImageJ it is possible to perform a variety of common image processing tasks such as image classification, binary / semantic / instance / panoptic segmentation, denoising, deconvolution, virtual staining, regression, or super-resolution. 

## Conditions of use
The DeepImageJ project is an open-source software (OSS) under the BSD 2-Clause License. All the resources provided here are freely available. As a matter of academic integrity, we strongly encourage users to include adequate references whenever they present or publish results that are based on the resources provided here. 

## References
- Cite the appropriate work that is bundled into DeepImageJ (deep learning model developers and/or trainers).
- Fuster-Barcelo, C., Garcia Lopez de Haro, C., Gomez-de-Mariscal, E., Ouyang, W., Olivo-Marin, J. C., Sage, D., & Munoz-Barrutia, A. (2024). Bridging the Gap: Integrating Cutting-edge Techniques into Biological Imaging with deepImageJ. bioRxiv, 2024-01.
- E. Gómez-de-Mariscal, C. García-López-de-Haro, W. Ouyang, L. Donati, E. Lundberg, M. Unser, A. Muñoz-Barrutia, D. Sage, DeepImageJ: A user-friendly environment to run deep learning models in ImageJ. Nat Methods 18, 1192–1195 (2021).
[https://doi.org/10.1038/s41592-021-01262-9](https://doi.org/10.1038/s41592-021-01262-9)

## Technical requirements for DeepImageJ
<img src="https://fiji.sc/site/logo.png" align="right" width="75"/>
<img src="https://imagej.net/media/icons/imagej.png" align="right" width="75"/>
<img src="https://imagej.net/media/icons/imagej2-shadow.png" align="right" width="75"/>

- DeepImageJ is written in ImageJ1, so it can be used in either [ImageJ1](https://imagej.nih.gov/ij/), [ImageJ2](https://imagej.net/ImageJ2), or [Fiji](https://fiji.sc/).

### System requirements
Operating systems (same requirements as for ImageJ/Fiji software).
* Windows
* Mac OSX
* Linux.

### The latest release of DeepImageJ
- Find it at GitHub releases (https://github.com/deepimagej.github.io/deepimagej-plugin/releases).

## deepImageJ dependencies
The `.jar` executables included in the Dependencies folder and needed to run the plugin are:
- dlmodel-runner
- imglib2-6.2.0.jar
- gson-2.10.1.jar
- snakeyaml-1.33.jar

### PyTorch dependencies for Windows OS
Pytorch is available for MacOs and Linux/Unix Operating Systems after the common installation. However, to use PyTorch models in Windows OS it is necessary to install Visual Studio 2019 redistributable:
- Go to [https://support.microsoft.com/en-us/help/2977003/the-latest-supported-visual-c-downloads](https://support.microsoft.com/en-us/help/2977003/the-latest-supported-visual-c-downloads)
- Download Visual Studio 2019 redistributables and install them:
  - Go to [https://visualstudio.microsoft.com/es/downloads/](https://visualstudio.microsoft.com/es/downloads/) and install Visual Studio 2019

     ![](https://github.com/deepimagej/deepimagej-plugin/raw/master/wiki/visual-studio.png)