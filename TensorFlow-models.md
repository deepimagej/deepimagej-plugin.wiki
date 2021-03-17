# TensorFlow models in DeepImageJ

DeepImageJ can load TensorFlow models thanks to the TensorFlow Java API developed by the TensorFlow team:
* TensorFlow Java: https://www.tensorflow.org/install/lang_java_legacy
* GitHub repository for TensorFlow models >= 2.3.1: https://github.com/tensorflow/java

As deepImageJ is synchronized with ImageJ's TensorFlow manager, it can only load TensorFlow models until version 1.15. Exceptionally, some TensorFlow models trained with versions <= 2.2 can be loaded.

TensorFlow models have to be stored as [`SavedModel`](https://www.tensorflow.org/tutorials/keras/save_and_load#savedmodel_format) (also called `SavedModelBundle`). When doing so, the saved model is self-contained, i.e. we do not need the original Python code to build the model architecture. To load this model deepImageJ, it is important to use always the same tags, therefore, in TensorFlow <= 1.15, we can use the next code lines to store the model:

```python
from tensorflow import saved_model
from keras.backend import get_session

builder = saved_model.builder.SavedModelBuilder('saved_model/my_model')
signature = saved_model.signature_def_utils.predict_signature_def(
             # dictionary of 'name' and model inputs (it can have more than one)
            inputs={'input': model.input},
            # dictionary of 'name' and model outputs (it can have more than one)
            outputs={'output': model.output})
signature_def_map = {saved_model.signature_constants.DEFAULT_SERVING_SIGNATURE_DEF_KEY: signature}
builder.add_meta_graph_and_variables(get_session(), [saved_model.tag_constants.SERVING], signature_def_map=signature_def_map)
builder.save()
```
Note that the TensorFlow Java API calls to the same con in C++ as the TensorFlow library in Python, so the performance of the models in deepImageJ is ensured.