### keras rl

[keras rl文档](http://keras-rl.readthedocs.io/en/latest/)

### keras GPU setting

在多GPU机器上和其他人共用GPU时，可以使用tensorflow设定GPU [soft_placement](https://www.tensorflow.org/guide/using_gpu#using_a_single_gpu_on_a_multi_gpu_system)（即自动给operation分配可用设备而不是单单使用特定设备）以及[allow_growth](https://www.tensorflow.org/guide/using_gpu#allowing_gpu_memory_growth)（即基于运行时情况动态分配GPU显存而非默认的分配GPU全部显存）。

tensorflow中的相关代码如下：
```python
config = tf.ConfigProto(allow_soft_placement=True)  
config.gpu_options.allow_growth = True  
session = tf.Session(config=config, ...)
```
keras默认使用global tf session，但是我们可以将之修改为我们设定的custom session，以实现soft_placement和allow_growth：
```python
import tensorflow as tf  
from keras.backend.tensorflow_backend import set_session  
config = tf.ConfigProto(allow_soft_placement=True)  
config.gpu_options.allow_growth = True  # dynamically grow the memory used on the GPU  
sess = tf.Session(config=config)  
set_session(sess)  # set this TensorFlow session as the default session for Keras  
```
[ref git issue](https://github.com/keras-team/keras/issues/4161)