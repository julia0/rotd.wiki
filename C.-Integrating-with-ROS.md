## Instructions<br />

ROS package: ETH Zurich Robotic Systems Lab, https://github.com/leggedrobotics/darknet_ros 

In cloned ROS package, per their instructions...
1. Add custom .weights file to "catkin_workspace/src/darknet_ros/darknet_ros/yolo_network_config/weights/". Weights files are not provided in this rotd repo for memory sake. 
2. Add yolo-bdd.cfg as given in this repo under rotd/cfg to "catkin_workspace/src/darknet_ros/darknet_ros/yolo_network_config/cfg/". Make sure to change batch and subdivisions for both to equal 1.
3. Add yolo-bdd.yaml as given in this repo under rotd/cfg to "catkin_workspace/src/darknet_ros/darknet_ros/config/". *NOTE: Will need to change the weights file listed in this .yaml according to the name of the .weights file you use. 
4. In launch file change path in line "<rosparam command="load" ns="darknet_ros" file="$(find darknet_ros)/config/your_config_file.yaml"/>" where "your_config_file" should be "yolo-bdd".