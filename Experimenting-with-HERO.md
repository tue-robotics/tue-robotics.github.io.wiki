# Gathering Sensor Data
If you want to gather raw (unprocessed) sensordata there are various ways of doing so. This tutorial will recommend a recommended method for each sensor

## rosbag record
As a general note, [rosbag](http://wiki.ros.org/rosbag) can be used to easily save data as long as it is passed over a topic. The topics for the sensors on HERO are: ****#TODO check all of these****
* laser range finder: 
    * raw: /hero/base_scan
    * filtered: /hero/base_laser/scan
* Head RGBD camera:
    * rgb image: /hero/head_rgbd_sensor/rgb/image_raw
    * depth image: /hero/head_rgbd_sensor/depth_registered/image
    * camera info: /hero/head_rgbd_sensor/rgb/camera_info
* Wrist Force Torque sensor:
    * raw data: /hero/wrist_wrench/raw
    * filtered data: /hero/wrist_wrench/compensated
* base bumper
    * front: /hero/base_f_bumper_sensor
    * back: /hero/base_b_bumper_sensor

## Image saver
Just an rgbd image is often not enough for most sensor processing. Another important factor is the pose of the sensor at that point in time. For that reason the [image saver](https://github.com/tue-robotics/ed_sensor_integration/tree/master/ed_sensor_integration#tools) tool was created.