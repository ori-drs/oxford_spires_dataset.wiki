Although we provide processed images in the dataset, the images in the rosbags are the raw images. For this reason, we provide a ROS2 package (with a branch in ROS1) to process the images provided in the rosbags, which includes white-balancing, gamma correction, vignetting, etc.:

[raw_image_pipeline](https://github.com/ori-drs/raw_image_pipeline)

You can run the launch file: 

`roslaunch raw_image_pipeline_ros raw_image_pipeline_node.launch`

The launch file should be configured with the input topic:

```xml
<arg name="input_topic"  default="alphasense_driver_ros/cam0/debayered/image/compressed"/>
```

It is possible to select the modules in the launch file. Below is an example of white balance:

```xml
<!-- Modules -->
<arg name="debayer/enabled"                      default="false"/>
<arg name="flip/enabled"                         default="false"/>
<arg name="white_balance/enabled"                default="true"/>
<arg name="color_calibration/enabled"            default="false"/>
<arg name="gamma_correction/enabled"             default="false"/>
<arg name="vignetting_correction/enabled"        default="false"/>
<arg name="color_enhancer/enabled"               default="false"/>
<arg name="undistortion/enabled"                 default="false"/>
```