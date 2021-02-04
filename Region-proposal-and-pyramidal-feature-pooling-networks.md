# Pyramidal pooling models in DeepImageJ

DeepImageJ supports image processing networks with miscellaneous inputs and outputs. Some region proposal networks (RPN) or pyramidal feature pooling like [RetinaNet][retinanet] are interesting use-cases for detection, instance segmentation or panoptic segmentation tasks. In particular, the [Mask R-CNN][mask_rcnn] is a well-known architecture that has proven a great potential to perform panoptic segmentation. The inference with these networks is slightly different from other architectures as they have different inputs that determine what is the output deployed by the model. 

  * The Mask R-CNN extracts many features of the input image and generates candidate bounding boxes of different sizes and aspect ratios. These bounding boxes are scaled to a specific size so they can be processed. Then, regression and classification of the bounding boxes are performed, so it is decided whether it contains an object of interest and which object-class it represents. Finally, the winning bounding boxes are processed to extract the binary masks of the object contained on each of the bounding boxes.

To generate the proper inputs, DeepImageJ uses pre- and post-processing routines in Javascript. Take a look at our [GitHub repository](https://github.com/deepimagej/deepimagej-java-processing) with the code for the [Mask R-CNN implemented in Keras](https://github.com/matterport/Mask_RCNN).

## Build a DeepImageJ bundled model of the Mask R-CNN

In the following lines, we detail the steps to build a DeepImageJ bundled model of a trained Mask R-CNN.
- Drag and drop the folder containing the trained model. 
- Click on the checkbox that asks if the model corresponds to a pyramidal pooling model
- You will see a list of all the inputs and outputs defined in the [Mask R-CNN Keras model](https://github.com/matterport/Mask_RCNN).
- **Inputs**
  - Input_image: the image tensor that is processed. For the moment DeepImageJ only supports 2D images for these kind of networks.
  - Input_image_meta: vector tensor where each of the entries corresponds to a label for each of the classes. Labels go from `0` to `n – 1`, where `n` is the number of the different classes used in the classification.
  - Input_anchors: matrix containing the proposed vertices for the regions (bounding boxes) where features are going to be searched. The vertices are proposed at each of the pooling layers.






  [mask_rcnn]: https://ieeexplore.ieee.org/document/8237584
  [retinanet]: https://ieeexplore.ieee.org/document/8237586
