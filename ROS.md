# ROS

## MoveIt2
https://www.ncnynl.com/archives/202110/4678.html
https://moveit.picknik.ai/humble/doc/tutorials/tutorials.html
從原代碼編譯有夠久的

## 運動學
https://www.coursera.org/learn/robotics1/

## rviz的警告訊息
Warning: Ignoring XDG_SESSION_TYPE=wayland on Gnome. Use QT_QPA_PLATFORM=wayland to run on Wayland anyway.

https://blog.csdn.net/qq_37307332/article/details/123328249

```bash
sudo nano /etc/gdm3/custom.conf
#WaylandEnable=false 移除駐節#
重開機
```

## ros2-launch

與1代不同launch檔修改之後，必須要執行colcon build 才會生效

`CMakeLists.txt`要新增下列代碼才能使用packages路徑來launch
```CMake
# Install launch files.
install(DIRECTORY
  launch
  DESTINATION share/${PROJECT_NAME})
```


# [Home](Home)