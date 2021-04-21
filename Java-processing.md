# Java pre- and post-processing

DeepImageJ is compatible with pre- and post-processings in Java. Java routines can be faster and more efficient than simple ImageJ macro scripts. However, packing these routines together with a Deep Learning model in a ready-to-use manner is slightly more difficult. 

DeepImageJ loads Java external programs in a similar way to what ImageJ does with external plugins. To create a Java pre- and post-processing routines follow the next steps:

* Create a new Java project. You can create a standard Java program or use build tools such as Gradle or Maven.

* Add the `DeepImageJ-2.1.0.jar`([here](https://github.com/deepimagej/deepimagej-plugin/releases/download/2.1.4-SNAPSHOT/DeepImageJ_-2.1.4-SNAPSHOT.jar)) and `ij.jar` ([here](https://imagej.nih.gov/ij/download.html)) dependencies using the most suitable version for your scripts. You will need to use methods and objects from those executables. Note that the accessibility to Java code is a new feature in the DeepImageJ 2.1 release, i.e. previous versions of DeepImageJ will not work with this. In the caption below, those jars are added to the path, as it is a simple Java project:

  ![](https://github.com/deepimagej/deepimagej-plugin/raw/master/wiki/java-1.png)

* The program has to contain a class that implements the DeepImageJ interface `deepimagej.processing.PreProcessingInterface` (for pre-processing routines) or `deepimagej.processing.PreProcessingInterface` (for post-processing routines). DeepImageJ will then recognize the methods `preProcessingRoutineUsingMap` or `postProcessingRoutineUsingMap` as the methods to apply to the images in the pre- or post-processing, respectively.

* Java pre- can be used to generate inputs for the model. The method `preProcessingRoutineUsingMap` has to return a `HashMap<String, Object>` where each of the keys is named after each of the inputs to the model. The objects can be either ImagePlus ImageJ objects, Tensorflow Java tensors, or DJL NDArrays. If the processing uses tensors, you should add the `libtensorflow-X.Y.Z.jar` and `libtensorflow_jni-X.Y.Z.jar` (where `X.Y.Z` is the version for your model) to the build path. If it includes NDArrays, the Deep Java Library dependencies should be added instead.

  ![](https://github.com/deepimagej/deepimagej-plugin/raw/master/wiki/java-2.png)
  ![](https://github.com/deepimagej/deepimagej-plugin/raw/master/wiki/java-3.png)

* Similarly to pre-processing, the post-processing method takes as input another `HashMap<String, Object>`, where each key is named after each of the outputs of the model. The objects can be either an ImagePlus, if the output was defined as `Image` in DeepImageJ Build Bundled Model, or they can be an ImageJ `ResultsTable` if the output was defined as a list. Then, in the post-processing program, you can use those objects to perform any action. Note that ResultsTable only has rows and columns, thus the number of output dimensions for a tensor is limited to 2. Only 3 dimensions are allowed if one of them represents the batch. Nonetheless, the batch size should always be 1.

* Debugging inside the DeepImageJ is not possible, so make sure the program works before using it directly within DeepImageJ.

* Once the script is finished make an executable. It can be either a `.jar` or a `.class` file.

* **Warning:** If the program uses any other external Java library, it is advisable to package it together with the program in the same executable. If not, the program will not work. Alternatively, one could add the .jar executable to the DeepImageJ Bundled Model, document it in the description of the model, and guide the user in the description of the model to copy the `.jar` dependencies into the `jars` directory of ImageJ/Fiji. Note that many dependencies might be provided by a certain server, such as the Update Sites of ImageJ. Also, a user may have different versions of those dependencies already installed in ImageJ so rather than providing the dependencies within the model, we strongly recommend to guide the user into their installation.