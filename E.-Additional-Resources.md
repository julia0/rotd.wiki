## Additional Resources

### Primary Sources<br /><br /> 

* [Source Code] [ROS Package](https://github.com/leggedrobotics/darknet_ros): ETH Zurich Robotic Systems Lab, Marko Bjelonic and Marco Hutter.

* [Advice] [Improving Object Detection](https://github.com/AlexeyAB/darknet#how-to-improve-object-detection)

### Further Reading<br /><br />

* [Paper] Previous YOLO versions: [YOLOv1](https://arxiv.org/pdf/1612.08242.pdf), [YOLOv2](https://arxiv.org/pdf/1506.02640.pdf)
 
### Helpful Links<br /><br />

* [Explanation] [YOLOv3 training outputs](https://github.com/AlexeyAB/darknet/issues/636#issuecomment-381400954)
* [Explanation] [YOLO configuration parameters](https://github.com/AlexeyAB/darknet/issues/279). Note: mildly outdated, but still contains relevant information. Consult yolov3.cfg source code file. 
* [Explanation] [Validation data set not used during training](https://github.com/pjreddie/darknet/issues/491)
* [Issue] [Importance of anchor boxes](https://github.com/pjreddie/darknet/issues/901)
* [Issue] [Changing network resolution/size](https://github.com/AlexeyAB/darknet/issues/1028)
* [Issue] [GPU usage and optimization](https://github.com/pjreddie/darknet/issues/754)

### Minor Notes and Tips<br /><br />

* If need to change when weights saved to backup, it is in darknet/src/writing.c line 74. Line “if(get_current_batch(net)%100 == 0)” can be changed to “if(get_current_batch(x)%100 == 0)” where x is our chosen value.
* To see the different learning rate schedules that can be implemented, see darknet/src/network.c in function get_current_rate lines 95-117. The different cases following "switch (net.policy)" outline the possible options. To actually change to one of these options, modify the yolo configuration file line 21 "policy=steps" by replacing steps with one of the other cases listed.
* YOLO optimization & regularization overview: YOLO’s default optimization architecture is SGD (mini-batch, as per train_network in network.c https://github.com/AlexeyAB/darknet/blob/master/src/network.c) with momentum, decay, scheduled learning rate change, and batch normalization (for convolutional layers). Primary regularization techniques used are decay (as mentioned), data augmentation, and random resizing of the network. The aforementioned values can be adjusted in the yolo configuration file.
* For a given batch, if all images in the training data set have already been used, the network will default to reuse images to fill up the batch size.
* Fine-tuning YOLO ("cheap" transfer learning -- faster but less accurate): 

## Related Work<br /><br />

* [Keras YOLOv3 implementation](https://github.com/qqwweee/keras-yolo3); [Issues/Community: comparing results for BDD data set](https://github.com/qqwweee/keras-yolo3/issues/132)
* 2018 BDD object detection challenge, 2nd place team [CFENet](https://arxiv.org/abs/1806.09790);  [All BDD challenge papers](http://www.wad.ai/paper.html)

