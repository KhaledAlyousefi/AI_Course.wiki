If you want TensorFlow to not allocate memory for "all of the GPUs", add the following to your script:

```
#!python

import os
os.environ["CUDA_VISIBLE_DEVICES"]="0"
```

This will make it so that only the 0th GPU is visible to TensorFlow.
In your case, you can choose any in the range [0, 3].
If you wanted, for example, the 0th and 2nd GPUs to both be visible, replace "0" with "0,2".

If you want TensorFlow to not allocate "all of the memory" for the GPUs visible to it, then add:

```
#!python

from keras import backend as K
config = tf.ConfigProto()
config.gpu_options.allow_growth=True
sess = tf.Session(config=config)
K.set_session(sess)
```
[[Source]](https://github.com/keras-team/keras/issues/6031#issuecomment-289921206)


Limit your GPU memory usage in Keras:

```
#!python

import tensorflow as tf
from keras.backend.tensorflow_backend import set_session
config = tf.ConfigProto()
config.gpu_options.per_process_gpu_memory_fraction = 0.3
set_session(tf.Session(config=config))
```