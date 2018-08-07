## Set up with Darknet, YOLO v3 and BDD Dataset

## Instructions<br />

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

## Pausing and Restarting Training<br />

Run command "./darknet detector train data/bdd.data cfg/yolo-bdd.cfg backup/yolo-bdd_XXXX.weights" to continue training from "XXXX" weights. To keep logging outputs, add "2>&1 | tee FILE_NAME.txt" to end of command as before, using a different file name for a new file. 


## Analysis and Next Steps<br />

* It is also important to note that because of the dataset is large (70K images for training) and the default batch size is small (16, where 64 would be ideal), a significant number of iterations is needed. For context, 70K/16 = 4375 iterations are required for one epoch (where an epoch is one training run through the entire training dataset).
* Though loss values appear to converge after a seemingly minimal number of iterations, accuracy metrics (mAP, IOU, precision, recall, etc.) stabilize later. As such, while training, it is helpful to test training weights files (see wiki page "Testing Custom Detector") to track accuracy. To ensure the model is not overfitting (though highly unlikely in this case considering the large dataset), it can also be good to find the accuracy metrics of corresponding weight files on the **training** dataset.<br />

For example, listed below is mAP (AP across all 10 classes) and IOU (for threshold 0.25) for the model's performance on the BDD validation set (of size 10K) of weights files at different iterations. Range for both mAP and IOU is 0-1.

### Example Test Results [Iteration, Epoch: mAP, IOU]
_6.5K, 1.49_: 0.1055, 0.2114<br /> 
_20K, 4.57_: 0.1742, 0.3147<br /> 
_47.8K, 10.93_: 0.2078, 0.3240<br /> 
_50K, 11.43_: 0.3084, 0.5095<br />
_100K, 22.86_: 0.3713, 0.6073<br />
_150K, 34.29_: 0.3801, 0.6239<br />
_200K, 45.71_: 0.3983, 0.6429<br />
_249.9K, 57.12_: 0.3968, 0.5927<br />
_250K, 57.14_: 0.3785, 0.5629<br />
_270K, 61.71_: 0.4005, 0.5826<br />
_270.1K, 61.74_: 0.3997, 0.6020<br />
_300K, 68.57_: 0.4085, 0.6276<br />
_350K, 80_: 0.3952, 0.6061<br />
_369.4K, 84.43_: 0.4130, 0.6374<br />


* Improvement in mAP and IOU tapers off after approximately 150K iterations. This is interesting to note because the network was only trained for about 34 epochs by this point. (Training for 100 - 600+ epochs is usually appropriate for multi-class detectors). 
* Variance in accuracy between close weight files (see 47.8K vs 50K and 249.9K vs 250K) is largely a result of the small batch size. 
* Low accuracy can partly be accounted for by the difficulty of the BDD dataset, but I suspect significant improvements could be made by optimizing the network configuration (see wiki page titled "Next Steps").
 ** In the future, I would strive for and expect a lower loss convergence value. Per YOLO/darknet documentation, it should ideally be below 1, but given the BDD level of difficulty, I am uncertain whether such a goal is plausible (see wiki page "Next Steps").