## Additional Resources

### Primary Sources<br /><br /> 

* [Advice] [Improving Object Detection](https://github.com/AlexeyAB/darknet#how-to-improve-object-detection)

### Further Reading<br /><br />
 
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