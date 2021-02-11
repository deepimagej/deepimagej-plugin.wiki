# Pyramidal pooling models in DeepImageJ

DeepImageJ supports image processing networks with miscellaneous inputs and outputs. Some region proposal networks (RPN) or pyramidal feature pooling like [RetinaNet][retinanet] are interesting use-cases for detection, instance segmentation, or panoptic segmentation tasks. In particular, the [Mask R-CNN][mask_rcnn] is a well-known architecture that has proven a great potential to perform panoptic segmentation. The inference with these networks is slightly different from other architectures as they have different inputs that determine what is the output deployed by the model. 

  * The Mask R-CNN extracts many features of the input image and generates candidate bounding boxes of different sizes and aspect ratios. These bounding boxes are scaled to a specific size so they can be processed. Then, regression and classification of the bounding boxes are performed, so it is decided whether it contains an object of interest and which object-class it represents. Finally, the winning bounding boxes are processed to extract the binary masks of the object contained on each of the bounding boxes.

To generate the proper inputs, DeepImageJ uses pre- and post-processing routines in Javascript. Take a look at [our GitHub repository](https://github.com/deepimagej/deepimagej-java-processing) with the code for the [Mask R-CNN implemented in Keras](https://github.com/matterport/Mask_RCNN).

## Build a DeepImageJ bundled model of the Mask R-CNN

In the following lines, we detail the steps to build a DeepImageJ bundled model of a trained Mask R-CNN.
- Drag and drop the folder containing the trained model. 
- Click on the checkbox that asks if the model corresponds to a pyramidal pooling model

  ![](https://github.com/deepimagej/deepimagej-plugin/raw/master/wiki/dij-maskrcnn-1.png)

- You will see a list of all the inputs and outputs defined in the [Mask R-CNN Keras model](https://github.com/matterport/Mask_RCNN).
- **Inputs**
  - Input_image: the image tensor that is processed. For the moment DeepImageJ only supports 2D images for these kind of networks.
  - Input_image_meta: vector tensor where each of the entries corresponds to a label for each of the classes. Labels go from `0` to `n – 1`, where `n` is the number of the different classes used in the classification.
  - Input_anchors: matrix containing the proposed vertices for the regions (bounding boxes) where features are searched. The vertices are proposed at each of the pooling layers.

- **Outputs needed for inference**
  - Mrcnn_detection: matrix tensor containing the location of the object detected and the probability/score of its classification. The matrix has 6 columns and `n` rows, where `n` is the maximum number of objects that can be detected by the model. If the model only detects `m` objects in an image, `n-m` rows are going to be  0`s. Each row contains information for one object detected. The first four rows are the vertices of the bounding boxes of the objects detected. The coordinates are normalized and given in pixel units. The 5th row indicates the label of the object detected, i.e. the class. The last row corresponds to the probability of the object belonging to the class in which it was classified.
  - Mrcnn_mask: image output of the model. It is a stack of images of a fixed size. In the case of [matterport](https://github.com/matterport/Mask_RCNN) it is 28x28 with as many channels as classes, and as many slices as objects can be detected. Thus for a model that detects 81 classes and up to 100 objects per image, the stack will have 100 slices of 28x28 images of 81 channels. This mask is used to reconstruct the mask of the original input image using the information provided by the `mrcnn_detection` output. Each row of `mrcnn_detection` contains information for the corresponding slice. And the label number indicates the channel that contains the correct segmentation of that object. 
    - For example, for row 5, which has classified an object as class number 1, the pixels at `slice = 5`, `channel = 1` will be the scaled mask for an object in the image. This mask can be de-escaled from 28x28 pixels into its real size using the bounding box coordinates provided in the first four columns of the row.

- **Outputs needed only for training (not in DeepImageJ)**
  - Rpn_class: matrix used during training. It is optimized during training but it is not necessary during inference.
  - ROI: matrix used during training. It is optimized during training but it is not necessary during inference.
  - Mrcnn_box: matrix used during training. It is optimized during training but it is not necessary during inference.
  - Rpn_box: matrix used during training. It is optimized during training but it is not necessary during inference.

This is how the correct specification of inputs and outputs for the Mask R-CNN Keras model would look like:

  ![](https://github.com/deepimagej/deepimagej-plugin/raw/master/wiki/dij-maskrcnn-2.png)
  ![](https://github.com/deepimagej/deepimagej-plugin/raw/master/wiki/dij-maskrcnn-3.png)

- In the next step the interfaces asks for the specifications about the size of the inputs and outputs that will be used during the execution of the model. In this case, those are fixed, so there is nothing to type or include. 
- Drag&drop the Javascript/ImageJ-macros needed for the pre- and post-processing. Check out [our GitHub repository](https://github.com/deepimagej/deepimagej-java-processing) for the scripts needed in this case.








  [mask_rcnn]: https://ieeexplore.ieee.org/document/8237584
  [retinanet]: https://ieeexplore.ieee.org/document/8237586
