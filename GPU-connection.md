# GPU support in DeepImageJ
The Java libraries used by DeepImageJ can connect with an installed GPU using [CUDA]. Therefore, the connection can be made as long as the required version of CUDA and CUDAnn drivers is installed. 

The version is determined by the Java libraries used to load the models: Deep Java Library (PyTorch) and TensorFlow Java API. 

## GPU connection for PyTorch models.
- CUDA version 10.2. 

Having other CUDA versions installed might be a source of conflict. In Windows, if any version other than CUDA 10.2 is installed, the plugin will fail to load the model. [This is a known bug](https://github.com/awslabs/djl/discussions/126). 

If you experience this error and DeepImageJ can not execute the PyTorch model:
- Remove `CUDA_PATH` (if exists) from your system environment variables.
- Make sure that your PATH does not include any directory or file with the words `Nvidia` or `CUDA`.
  - Go to `Edit the system environment variables` or `Edit environment variables for your account`.
  - Click on `Environment variables`.
  - Check the `Path` and `CUDA_PATH` variables (note that Windows is not case sensitive so they might be written as `PATH` or `path`).

## GPU connection for TensorFlow models.
* TensorFlow 1.12: CUDA 9.0 and corresponding CUDnn and drivers. 
* TensorFlow 1.15: CUDA 10.0 and corresponding CUDnn and drivers.

To run the plugin in GPU mode, the dependency `libtensorflow_jni-1.15.0` has to be substituted by `libtensorflow_jni_gpu-1.15.0`. This can be done automatically with the TensorFlow version manager in ImageJ2 and Fiji.

**There should only be one of those two dependencies installed in the ImageJ/Fiji directory.**

Further information can be found at:
- https://github.com/CSBDeep/CSBDeep_website/wiki/CSBDeep-in-Fiji-%E2%80%93-Installation
- https://github.com/tensorflow/tensorflow/issues/16660

  [CUDA]: https://blogs.nvidia.com/blog/2012/09/10/what-is-cuda-2/