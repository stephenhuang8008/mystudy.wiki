zip : zip two matrix into one, google search for details

This dictionary contains several keys. The probabilities key holds a list of three floating-point values, each representing the probability that the input example is a particular Iris species.

The class_ids key holds a one-element array that identifies the most probable species.
 
 'class_ids': array([2])

 class_id = pred_dict['class_ids'][0]

 probability = pred_dict['probabilities'][class_id]

 ==== what's graph different from eager in coding details ?

