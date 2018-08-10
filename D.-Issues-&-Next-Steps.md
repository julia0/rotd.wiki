## Issues

<br />1. Detection up-close
* **[Issue]** Though relevant across most classes, primarily problematic for people and riders (cyclists). Probably due to lack of representation in the dataset. The dataset most likely does not contain enough occurrences of these (dynamic) objects very close to the vehicle. As a result, the detector might not be adept at recognizing objects when the object to image size ratio is new (larger in this case). Possible solutions include data augmentation and using additional data. 
* **[Solution A]** Data augmentation: Crop images (especially those containing people and riders) significantly so training data has examples where people/riders take up a large portion of the image. To do so, can increase the 'jitter= ' config value in some/all of the three [yolo] layers. The default jitter value is 0.3 with range 0-1, with higher values corresponding to more significant cropping. Would be good to check that enough crops do result in only parts of people/riders being visible (eg. to train for a future case of partial object obstruction). In other words, check that changing 'jitter' is effective specifically for objects of interest (as opposed to only cars, a greater represented class, for ex). See issue #2, 'Partially obstructed objects', for more information.
* **[Solution B]** Additional data: Add more data with pedestrians/riders to the BDD set. Just by increasing the proportion of these objects in the dataset, the network should learn to detect them better (and likewise, their class-specific mAP's should increase as well). In addition, it is very important that this new data already have great object to image size ratio diversity or that data augmentation is performed, as explained above. 
* **[Solution C]** Other: Use new (custom) anchor boxes by k-means clustering. Default anchor boxes were used from yolov3, so generating these priors from the custom dataset could remedy some of the difficulties related to object aspect ratio.<br /><br />

2. Partially obstructed objects
* **[Issue]** Partially obstructed objects, notably traffic signs, pedestrians, and riders, are not always detected. Probably a result of lack of such examples in the training data + insufficient data augmentation. 
* **[Solution A]** Data augmentation: in addition to increasing the 'jitter= ' value in the configuration file, it could be beneficial to pre-process labels specifically for objects of interest. For example, it might be useful to "cut off" horizontal/vertical sections by editing the x/y coordinates of training data labels. Specifically for YOLO label formatting, these edits would need to be made before running 'convert_labels.py' as they would change the object's center (x, y) coordinates and x/y object to image size ratio(s).<br /><br />

3. Detection stability/consistency 
* **[Issue]** Objects may be detected in certain frames but not all in a given time frame. Implication of issue is greater for dynamic objects (eg. people and cyclists) due to safety concerns. 
* **[Solution A]** Within the greater ROS (or other) pipeline, build redundancy in the system for localizing and **tracking** dynamic objects. 
* **[Solution B]** Improve the training process for object detection as a whole (see below: "Hypotheses for improving training process") and/or specifically for dynamic objects of interest (see above: Issue 1, Solution B "Additional Data"). 
* **[Solution C]** Visually examine results. If inconsistency seems connected to light exposure, color, angle, etc., retraining with increased data augmentation may help. Adjust these settings (ie. angle, saturation, exposure, hue) in the yolo configuration file and retrain. Note: it will likely be necessary to train for more iterations because of the (computationally) increased variance/diversity of the dataset. The up-side should be a more robust model.<br /><br />

4. Detecting objects close together
* **[Issue]** Associated with network and/or image resolution.
* **[Solution A]** Post-training: increase network size (width= and height= ) in yolo configuration file. Must be multiples of 32 (exs to try: 416x416, 608x608, 832x832). Word of warning, drastically increasing network size (eg. trained with 416x416 but detecting with 832x832) may not yield good results because anchor boxes were configured for 416x416 during training. In this case, 608x608 would be okay since the configuration setting random=1 in each of the three [yolo] layers enabled random yolo network resizing during training which should have covered the 608x608 resolution. Finally, if possible, increase input image resolution. The network should be robust to taking in various input image resolutions with no anchor box related issues and no retraining required. 
* **[Solution B]** Pre-training: increase network size (width= and height= ) in yolo configuration file and train. As discussed above, these values must be multiples of 32 (exs to try: 416x416, 608x608, 832x832). Again, if dramatically increasing size, it will be necessary to regenerate anchor boxes (as they should be based relative to the training width= and height= size set). <br /><br />


## Future Experiments
### Hypotheses for improving training process<br /><br />

1. Increase batch size.<br />
* **[How]** Sufficient computational resources provided, increase the batch size to 64 (current default being 16) in the yolo configuration file. Preferable to not increase subdivisions (ie. better to keep at 16, but if need to, can increase to 32 or 64). 
* **[Reasoning]** _Greater batch sizes should yield less variance in loss values from batch to batch. Since the network will "look" at more images/objects for each iteration before updating weights, training should be more "smooth"._<br /><br />

2. Generate custom anchor boxes.<br />
* **[How]** Could use built-in function by running command "./darknet detector calc_anchors data/bdd.data -num_of_clusters 9 -width 416 -height 416", according to AlexeyAB (https://github.com/AlexeyAB/darknet). Then replace the default anchors value list in each of the 3 [yolo] layers in the configuration file with these outputs.<br />
* **[Reasoning]** _YOLO greatly depends on these priors when predicting possible bounding boxes. Though Alexey mentions that using the default anchors is acceptable, accuracy should improve with customization. The command above generates anchor boxes by k-means clustering. There should be 9 anchors, each as an object (width, height) pair. As explained by Alexey, for YOLO v3, the (width, height) are relative to the resized network (as set by the **network** width= and height= in the configuration file), and **not** the image resolution._<br /><br />  

3. Increase network size during training.<br />
* **[How]** Before training, in the configuration file, increase width= and height= to 608 and 608 respectively. Would be beneficial (though not absolutely necessary) to regenerate anchor boxes (see above hypothesis #2). 
* **[Reasoning]** _Since the model did not overfit, the dataset is large, and mAP is quite low (approximately 45%) even after 500K+ iterations, increasing the network size/resolution should increase accuracy._  
* **[Trade-offs]** Time. Again, if maintain such network size for detection, will face approximately 1.5x slower speeds (as tested on TitanX **without** OpenCV or CUDNN_HALF configuration settings).