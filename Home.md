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


**Pausing and Restarting Training**

Run command "./darknet detector train data/bdd.data cfg/yolo-bdd.cfg backup/yolo-bdd_XXXX.weights" to continue training from "XXXX" weights. To keep logging outputs, add "2>&1 | tee FILE_NAME.txt" to end of command as before, using a different file name for a new file. 


**Testing Custom Detection Results**

1. Find saved weights files under darknet/backup as yolo-bdd_XXXX.weights
2. Create annotations and "test.txt" file for test images using script "convert_labels.py" from this repo. No need to move testing images to the darknet repo, as "test.txt" will be created in darknet and it lists the absolute paths to the images.  
* To output text results of detected objects (& confidence) in images (.jpg format) listed in "data/train.txt" to file "result.txt" instead of to console, run the following command: "./darknet detector test data/bdd.data cfg/yolo-bdd.cfg backup/yolo-bdd_XXXX.weights -dont_show -ext_output < data/train.txt > result.txt"
* Note: to save output images with visualized bounding boxes (as .png; not using OpenCV) replace image.c file in darknet with the one from this repo (under rotd/darknet). Run "list_imgs.py" script from this repo to generate file that points to which images to test and output visualizations. For example, can choose to only test and visualize every x-th image in testing image directory.


**Further integration with ROS**

ROS package: ETH Zurich Robotic Systems Lab, https://github.com/leggedrobotics/darknet_ros 

In cloned ROS package, per their instructions...
1. Add custom .weights file to "catkin_workspace/src/darknet_ros/darknet_ros/yolo_network_config/weights/". Weights files are not provided in this rotd repo for memory sake. 
2. Add yolo-bdd.cfg as given in this repo under rotd/cfg to "catkin_workspace/src/darknet_ros/darknet_ros/yolo_network_config/cfg/". Make sure to change batch and subdivisions for both to equal 1.
3. Add yolo-bdd.yaml as given in this repo under rotd/cfg to "catkin_workspace/src/darknet_ros/darknet_ros/config/". *NOTE: Will need to change the weights file listed in this .yaml according to the name of the .weights file you use. 
4. In launch file change path in line "<rosparam command="load" ns="darknet_ros" file="$(find darknet_ros)/config/your_config_file.yaml"/>" where "your_config_file" should be "yolo-bdd".
