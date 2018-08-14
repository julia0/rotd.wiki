## Set up with Darknet, YOLO v3 and BDD Dataset

## Instructions

1. Set up darknet, cloning https://github.com/AlexeyAB/darknet and compiling. (Last checked August 14 2018 master branch commit 7f9145729c2a2b64a7aeb3806f7c3d21771fce94)
* Adjust Makefile to settings (notably for GPU, CUDNN, and OpenCV). Run "make". _Note: if possible (ie. have Tensor Core), also set CUDNN_HALF=1 to speed up training 2x and detection/testing 3x._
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

## Pausing and Restarting Training

Run command "./darknet detector train data/bdd.data cfg/yolo-bdd.cfg backup/yolo-bdd_XXXX.weights" to continue training from "XXXX" weights. To keep logging outputs, add "2>&1 | tee FILE_NAME.txt" to end of command as before, using a different file name for a new file. 


## Analysis and Next Steps

* It is important to note that because the dataset is large (70K images for training) and the default batch size is small (16, though 64 would be ideal), a significant number of iterations is needed. For context, 70K/16 = 4375 iterations are required for one epoch (where an epoch is one training run through the entire training dataset).
* Though loss values appear to converge after a seemingly minimal number of iterations, accuracy metrics (mAP, IOU, precision, recall, etc.) stabilize later. As such, while training, it is helpful to test training weights files (see wiki page "Testing Custom Detector") to track accuracy. To ensure the model is not overfitting (though highly unlikely in this case considering the large dataset), it can also be good to find the accuracy metrics of corresponding weight files on the **training** dataset.<br />

For example, listed below is mAP (AP across all 10 classes) and IOU (for threshold 0.25) for the model's performance on the BDD validation set (of size 10K) of weights files at different iterations. Range for both mAP and IOU is 0-1.

### Example Test Results 

| Iteration | Epoch |   mAP   |   IOU   |
| --------- | ----- | ------- | ------- |
| 6.5K      | 1.49  | 10.55%  | 21.14%  |
| 20K       | 4.57  | 17.42%  | 31.47%  |
| 47.8K     | 10.93 | 20.78%  | 32.40%  |
| 50K       | 11.43 | 30.84%  | 50.95%  |
| 100K      | 22.86 | 37.13%  | 60.73%  |
| 150K      | 34.29 | 38.01%  | 62.39%  |
| 200K      | 45.71 | 39.83%  | 64.29%  |
| 249.9K    | 57.12 | 39.68%  | 59.27%  |
| 250K      | 57.14 | 37.85%  | 56.29%  |
| 270K      | 61.71 | 40.05%  | 58.26%  |
| 270.1K    | 61.74 | 39.97%  | 60.20%  |
| 300K      | 68.57 | 40.85%  | 62.76%  |
| 350K      | 80    | 39.52%  | 60.61%  |
| 369.4K    | 84.43 | 41.30%  | 63.74%  |
| 500K      | 114.29| 44.36%  | 65.14%  |

* Improvement in mAP and IOU tapers off after approximately 150K iterations. This is interesting to note because the network was only trained for about 34 epochs by this point. (Training for 100 - 600+ epochs is usually appropriate for multi-class detectors). 
* Variance in accuracy between close weight files (see 47.8K vs 50K and 249.9K vs 250K) is largely a result of the small batch size. 
* Low accuracy can partly be accounted for by the difficulty of the BDD dataset, but I suspect significant improvements could be made by optimizing the network configuration (see wiki page titled "Issues & Next Steps").
* In the future, I would strive for and expect a lower loss convergence value (and likewise, higher mAP and IOU scores). Per YOLO/darknet documentation, loss should ideally be below 1.0 (rather than the final approximate 5.0 reached and documented here), but given the BDD level of difficulty, I am uncertain whether such a goal is plausible (see wiki page "Issues & Next Steps").