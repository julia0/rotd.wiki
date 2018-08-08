## Issues

1. Detection up-close
* Though relevant across most classes, primarily problematic for people and riders (cyclists). Probably due to lack of representation in the dataset. The dataset most likely does not contain enough occurrences of these (dynamic) objects very close to the vehicle. As a result, the detector might not be adept at recognizing objects when the object to image size ratio is new (larger in this case because it is more up-close). Possible solutions include data augmentation and using additional data. 
* Data augmentation: Crop images (especially those containing people and riders) much more significantly
* Additional data:
* Other: Use new (custom) anchor boxes. Default anchor boxes were used from yolov3, so generating these priors according to the custom dataset could remedy some of the difficulties related to object aspect ratio. Use k-means clustering.   

## Future Experiments
### Hypotheses for improving custom detector results