zip : zip two matrix into one, google search for details

Since the Iris problem classifies 3 Iris species, we set n_classes to 3.

 Setting the buffer_size to a value larger than the number of examples (120) ensures that the data will be well shuffled.

Calling the tf.data.Dataset.repeat method without any arguments ensures that the train method has an infinite supply of (now shuffled) training set examples.

As a rule of thumb, smaller batch sizes usually enable the train method to train the model faster at the expense (sometimes) of accuracy.

There's no need to shuffle or repeat the test set examples.

This dictionary contains several keys. The probabilities key holds a list of three floating-point values, each representing the probability that the input example is a particular Iris species.

The class_ids key holds a one-element array that identifies the most probable species.
 
 'class_ids': array([2])

 class_id = pred_dict['class_ids'][0]

 probability = pred_dict['probabilities'][class_id]

 ==== what's graph different from eager in coding details ?

import tensorflow.contrib.eager as tfe

tf.enable_eager_execution()

model = tf.keras.Sequential

Basically, everywhere is different? a quick glimpse of code tells.

