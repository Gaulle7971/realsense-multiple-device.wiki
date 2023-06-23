# 【1】获取相机编号
单独插每个相机；
使用roslaunch realsense2_camera rs_camera.launch
查看相机的==serial number==
# 【2】修改realsense-ros中realsense2_camera的rs_multiple_devices.launch
修改serial_no_camera1的default即可