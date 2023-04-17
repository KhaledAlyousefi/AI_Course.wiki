All helper function should be [here](khaled_utils.py)


# Plot model history
```
#!python
def plot_history(history):
	plt.figure(figsize=(16,4))

	plt.subplot(1, 2, 1)
	plt.xlabel('Epochs')
	plt.ylabel('Loss')
	plt.title('Model Loss')
	plt.plot(history.history['loss'])
	plt.plot(history.history['val_loss'])
	plt.legend(['Training', 'Validation'], loc='upper right')

	plt.subplot(1, 2, 2)
	plt.xlabel('Epochs')
	plt.ylabel('Accuracy')
	plt.title('Model Accuracy')
	plt.plot(history.history['acc'])
	plt.plot(history.history['val_acc'])
	plt.legend(['Training', 'Validation'], loc='lower right')

	plt.show()
```
It will look like this:
![plot_history.png](https://bitbucket.org/repo/qEpBkq5/images/2326990574-plot_history.png)

# Keras Callbacks #

(https://keras.io/callbacks/)

# Record all epoch times using Keras callbacks
```
#!python
# Keras callback class to record times
''' Usage:
time_callback = TimeHistory()
model.fit(..., callbacks=[..., time_callback],...)
times = time_callback.times
total_time = np.sum(time_callback.times)
'''
class TimeHistory(keras.callbacks.Callback):
    def on_train_begin(self, logs={}):
        self.times = []

    def on_epoch_begin(self, batch, logs={}):
        self.epoch_time_start = time.time()

    def on_epoch_end(self, batch, logs={}):
        self.times.append(time.time() - self.epoch_time_start)
    

```

# Keras Check-Point Callback

*Application checkpointing* is a fault tolerance technique for long running processes. The benefits are:

- A **snapshot** of the state of the system is taken in case of system failure.
- Get the **best model** by outputting the model weights each time an improvement is observed during training.

```
#!python
from keras.callbacks import ModelCheckpoint
filepath="weights-improvement-{epoch:02d}-{val_acc:.2f}.hdf5"
checkpoint = ModelCheckpoint(filepath, monitor='val_acc', verbose=1, save_best_only=True, mode='max')
model.fit(..., callbacks=[..., checkpoint],...)
'''
...
Epoch 00138: val_acc did not improve
Epoch 00139: val_acc did not improve
Epoch 00140: val_acc improved from 0.83465 to 0.83858, saving model to weights-improvement-140-0.84.hdf5
Epoch 00141: val_acc did not improve
...
'''
# if you like to save some space on disk change the file name to:
filepath="weights.best.hdf5"
```

[How to Check-Point Deep Learning Models in Keras](https://machinelearningmastery.com/check-point-deep-learning-models-keras/)

### Save the model every 10 epochs

`checkpoint = ModelCheckpoint(... , period=10)`

### Resume training by loading a saved model
```
#!python
# Note: You have to create the model and compile it before loading the weights
# ...
# Load the model weights
import os
filename = 'weights-improvement-12-0.99.hdf5'
if os.path.isfile(filename):
    model.load_weights(filename)
    print ("The model has been loaded")
else:
    print ("%s does not exist"%filename)

# Continue Training
model.fit(...)
```

(http://parneetk.github.io/blog/neural-networks-in-keras/)

# EarlyStopping Callback

You can ask the network to stop training the model if there is no improvment after a certain number of epochs:
```
#!python
from keras.callbacks import EarlyStopping
earlystop = EarlyStopping(monitor='val_acc', min_delta=0.0001, patience=5, verbose=1, mode='auto')
model.fit(..., callbacks=[..., earlystop],...)
```
`min_delta`: minimum change in the monitored quantity to qualify as an improvement.

`patience`: number of epochs with no improvement after which training will be stopped.

(https://keras.io/callbacks/#earlystopping)

# TensorBoard Callback

```
#!python
from keras.callbacks import TensorBoard
from time import strftime
tensorboard = TensorBoard(log_dir="logs/{}".format(strftime('%Y_%m_%d_%H_%M_%S')))
model.fit(..., callbacks=[..., tensorboard],...)
```
Now, you can monitor the program by running this command: `tensorboard --logdir=logs/`. 

If you like to run TensorBoard on the docker container, run this command on the server:

`docker exec -it container_name tensorboard --logdir=/root/ipython/logs/ --port=16006`

Then connect to the server by adding `16006:localhost:16006`. The complete command will be:

`ssh -Y -L 16006:localhost:16006 -L 8080:localhost:8080  kalyouse@cs-gpu3.uccs.edu`

TensorBoard will be available on the local machine, here: http://localhost:16006

(https://keras.io/callbacks/#tensorboard).

# LearningRateScheduler Callback

[Using Learning Rate Schedules for Deep Learning Models in Python with Keras](https://machinelearningmastery.com/using-learning-rate-schedules-deep-learning-models-python-keras/)


[Back](https://bitbucket.org/kalyousefi/uccs/wiki)