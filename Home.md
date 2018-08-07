**Set-up with Darknet, YOLO v3 and BDD Dataset**

1. Set up darknet, cloning https://github.com/AlexeyAB/darknet and compiling
* Adjust Makefile to settings (notably for GPU, CDUNN, and OpenCV). Run "make". 
* Download pre-trained convolutional weights (https://pjreddie.com/media/files/darknet53.conv.74) to darknet. Should be "PATH_TO_DARKNET/darknet53.conv.74".
2. Download BDD Images and Labels from http://bdd-data.berkeley.edu/ 
3. Move training images to darknet. Note: it is not necessary to move labels or testing images to darknet. It is only necessary to remember/document their absolute paths for later use.
* Make directory "bdd" for custom detection under darknet/data. Should be "PATH_TO_DARKNET/data/bdd". 
* Move training images (all under "PATH_TO_IMAGES/images/100k/train") to this "bdd" directory. 
4. Make training annotation files
* Change paths in main in "convert_labels.py" from this repo ("julia0/rotd/convert_labels.py") and run
5. Copy/move custom configuration type files from this repo to darknet
* From dir "cfg" copy/move "bdd.data" to "PATH_TO_DARKNET/data".
* From dir "cfg" copy/move "bdd.names" to "PATH_TO_DARKNET/data".
* From dir "cfg" copy/move "yolo-bdd.cfg" to "PATH_TO_DARKNET/cfg". This .cfg is based off of yolov3 .cfg. 
6. Train model from darknet directory, running command "./darknet detector train data/bdd.data cfg/yolo-bdd.cfg darknet53.conv.74". To log outputs, add "2>&1 | tee FILE_NAME.txt" to end of command (applicable for Ubuntu) so is "./darknet detector train data/bdd.data cfg/yolo-bdd.cfg darknet53.conv.74 2>&1 | tee FILE_NAME.txt", where file of FILE_NAME.txt will be created in the darknet directory. 
7. With these configuration settings, starting loss value is approximately 1000. The model should converge to loss values between 5.0 and 7.0 after approximately 2.5K iterations and fluctuate between these two values (quite significantly due to the small batch size; batch size of 64, as recommended in YOLO would be preferable). At and past 50K iterations, loss should stabilize slightly more about 5.0. 
* It is also important to note that the significant number of iterations required is because of the large dataset (70K images for training) and the small configuration batch size set (16). Therefore, it requires 70K/16 = 4375 iterations for one epoch (where an epoch is a training run through the entire training dataset).
* Though loss values might appear to converge after seemingly minimal iterations, accuracy metrics (mAP, IOU, precision, recall, etc.) are still significantly compromised. For example, listed below are mAP (AP across all 10 classes) and IOU (for threshold 0.25) for the model's performance on the BDD validation set (of size 10K) of weights files at different iterations. Range for both mAP and IOU is 0-1.

> **Iteration, Epoch: mAP, IOU**<br /><br />
> 6.5K, 1.49: 0.1055, 0.2114<br />  
> 20K, 4.57: 0.1742, 0.3147<br />  
> 47.8K, 10.93: 0.2078, 0.3240<br /> 
> 50K, 11.43: 0.3084, 0.5095<br /> 
> 100K, 22.86: 0.3713, 0.6073<br />
> 150K, 34.29: 0.3801, 0.6239<br />
> 200K, 45.71: 0.3983, 0.6429<br />
> 249.9K, 57.12: 0.3968, 0.5927<br />
> 250K, 57.14: 0.3785, 0.5629<br />
> 270K, 61.71: 0.4005, 0.5826<br />
> 270.1K, 61.74: 0.3997, 0.6020<br />
> 300K, 68.57: 0.4085, 0.6276<br />
> 350K, 80: 0.3952, 0.6061<br />
> 369.4K, e: 0.4130, 0.6374<br />


* Improvement in mAP and IOU seems to taper off after approximately 150K iterations. This is interesting to note since the network has only been trained for approximately 34 epochs by this point. (In many cases, training for at least 100 and up to 600+ epochs is appropriate, especially for multi-class detections, as is relevant here.) Variance in accuracy between close weight files are largely a result of the small batch size (see 47.8K vs 50K; 249.9K vs 250K). The low accuracy values do speak to the difficulty of the BDD dataset, but significant improvements could likely be made by optimizing network configuration. Please see the bulleted point below and the section at the bottom of this page headlined "Hypotheses for Improving Model Further".
 
* In the future, we would strive for and expect a lower loss convergence value (ideally below 1, but given the level of difficulty of the BDD dataset, it is uncertain whether such a goal is plausible). For more information about possible future experiments to improve accuracy, see the bottom of this page, headlined "Hypotheses for Improving Model Further".  


**Pausing and Restarting Training**

Run command "./darknet detector train data/bdd.data cfg/yolo-bdd.cfg backup/yolo-bdd_XXXX.weights" to continue training from "XXXX" weights. To keep logging outputs, add "2>&1 | tee FILE_NAME.txt" to end of command as before, using a different file name for a new file. 


**Testing Custom Detection Results**

1. Find saved weights files under darknet/backup as yolo-bdd_XXXX.weights
2. Create annotations and "test.txt" file for test images using script "convert_labels.py" from this repo. No need to move testing images to the darknet repo, as "test.txt" will be created in darknet and it lists the absolute paths to the images.  
* To output text results of detected objects (& confidence) in images (.jpg format) listed in "data/train.txt" to file "result.txt" instead of to console, run the following command: "./darknet detector test data/bdd.data cfg/yolo-bdd.cfg backup/yolo-bdd_XXXX.weights -dont_show -ext_output < data/train.txt > result.txt"
* Note: to save output images with visualized bounding boxes (as .png; not using OpenCV) replace image.c file in darknet with the one from this repo (under rotd/darknet). Run "list_imgs.py" script from this repo to generate file that points to which images to test and output visualizations. For example, can choose to only test and visualize every x-th image in testing image directory.
3. To get metric results (mAP, IOU, F-1, etc.) run the following command: "./darknet detector map data/bdd.data cfg/yolo-bdd.cfg backup/yolo-bdd_XXXX.weights" where you should replace "XXXX" with the specific weights file you wish to run.
* When comparing test weight results, (in general) choose the weights file that gives the highest mAP and IOU.
* To get metric results on the **training** set, replace line 3 in bdd.data, "valid  = data/test.txt" with "valid = data/train.text". This can be helpful for tracking whether the model is overfitting or not. If validation accuracy trend largely follows the training accuracy over iterations in time (and does not decrease significantly over time, as would be indicative of overfitting), the model might not yet be running at capacity. 


**Further integration with ROS**

ROS package: ETH Zurich Robotic Systems Lab, https://github.com/leggedrobotics/darknet_ros 

In cloned ROS package, per their instructions...
1. Add custom .weights file to "catkin_workspace/src/darknet_ros/darknet_ros/yolo_network_config/weights/". Weights files are not provided in this rotd repo for memory sake. 
2. Add yolo-bdd.cfg as given in this repo under rotd/cfg to "catkin_workspace/src/darknet_ros/darknet_ros/yolo_network_config/cfg/". Make sure to change batch and subdivisions for both to equal 1.
3. Add yolo-bdd.yaml as given in this repo under rotd/cfg to "catkin_workspace/src/darknet_ros/darknet_ros/config/". *NOTE: Will need to change the weights file listed in this .yaml according to the name of the .weights file you use. 
4. In launch file change path in line "<rosparam command="load" ns="darknet_ros" file="$(find darknet_ros)/config/your_config_file.yaml"/>" where "your_config_file" should be "yolo-bdd".


**Hypotheses for Improving the Model Further**