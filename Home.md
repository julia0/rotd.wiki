**Dependencies & Requirements**
...

**Set-up with Darknet, YOLO v3 and BDD Dataset**

1. Set up darknet, cloning https://github.com/AlexeyAB/darknet and compiling
1.a. Adjust Makefile to settings (notably for GPU, CDUNN, and OpenCV). Run "make". 
1.b. Download pre-trained convolutional weights (https://pjreddie.com/media/files/darknet53.conv.74) to darknet. Should be "PATH_TO_DARKNET/darknet53.conv.74".
2. Download BDD Images and Labels from http://bdd-data.berkeley.edu/ 
3. Move training images to darknet
3.a. Make directory "bdd" for custom detection under darknet/data. Should be "PATH_TO_DARKNET/data/bdd". 
3.b. Move training images (all under "PATH_TO_IMAGES/images/100k/train") to this "bdd" directory. 
4. Make training annotation files
4.a. Change paths in main in "convert_labels.py" from this repo ("julia0/rotd/convert_labels.py") and run
5. Copy/move custom configuration type files from this repo to darknet
5.a. From dir "cfg" copy/move "bdd.data" to "PATH_TO_DARKNET/data".
5.b. From dir "cfg" copy/move "bdd.names" to "PATH_TO_DARKNET/data".
5.c. From dir "cfg" copy/move "yolo-bdd.cfg" to "PATH_TO_DARKNET/cfg". This .cfg is based off of yolov3 .cfg. 
6. Train model from darknet directory, running command "./darknet detector train data/bdd.data cfg/yolo-bdd.cfg darknet53.conv.74". To log outputs, add "2>&1 | tee FILE_NAME.txt" to end of command (applicable for Ubuntu) so is "./darknet detector train data/bdd.data cfg/yolo-bdd.cfg darknet53.conv.74 2>&1 | tee FILE_NAME.txt", where file of FILE_NAME.txt will be created in the darknet directory. 

**Testing Custom Detection Results**



