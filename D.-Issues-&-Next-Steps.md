## Issues

1. Detection up-close
* Though relevant across most classes, primarily problematic for people and riders (cyclists). Probably due to lack of representation in the dataset. The dataset most likely does not contain enough occurrences of these (dynamic) objects very close to the vehicle. As a result, the detector might not be adept at recognizing objects when the object to image size ratio is new (larger in this case). Possible solutions include data augmentation and using additional data. 
* [Solution] Data augmentation: Crop images (especially those containing people and riders) significantly so training data has examples where people/riders take up a large portion of the image. Would be okay and probably beneficial to also crop so that not all of the person/rider is visible (eg. to train for a future case of partial object obstruction). See issue #2, 'Partially obstructed objects', for more information.
* [Solution] Additional data: Add more data with pedestrians/riders to the BDD set. Just by increasing the proportion of these objects in the dataset, the network should learn to detect them better (and likewise, their class-specific mAP's should increase as well). In addition, it is very important that this new data already have great object:image size ratio diversity or that data augmentation is performed, as explained above. 
* [Solution] Other: Use new (custom) anchor boxes by k-means clustering. Default anchor boxes were used from yolov3, so generating these priors from the custom dataset could remedy some of the difficulties related to object aspect ratio.  <br />

2. Partially obstructed objects

## Future Experiments
### Hypotheses for improving custom detector results