# ROS

## ros2_control

### controller_manager

`controller_manager`3個重要的`node`

```shell
ros2 run controller_manager ros2_control_node
ros2 run controller_manager spawner
ros2 run controller_manager unspawner
```

### 範例 

https://control.ros.org/humble/doc/ros2_control_demos/doc/index.html



### launch了什麼與之間的關係

https://control.ros.org/humble/doc/ros2_control_demos/doc/index.html#installation

參考**Example 1: RRBot**

```shell
ros2 launch ros2_control_demo_example_1 rrbot.launch.py
```



切換控制器`forward_position_controller` -> `joint_trajectory_position_controller`

```shell
ros2 control load_controller joint_trajectory_position_controller
ros2 control set_controller_state joint_trajectory_position_controller inactive
# ros2 control set_controller_state forward_position_controller inactive
# ros2 control set_controller_state joint_trajectory_position_controller active
ros2 control switch_controllers --activate joint_trajectory_position_controller --deactivate forward_position_controller
```

測試控制器`joint_trajectory_position_controller`

```shell
ros2 launch ros2_control_demo_example_1 test_joint_trajectory_controller.launch.py
```





## RosTeamWS

https://rtw.stoglrobotics.de/master/index.html

可以簡化許多指令





## 錯誤訊息與解法

```bash
Starting >>> rqt_topic
--- stderr: rqt_topic                                                         
/home/user/.local/lib/python3.10/site-packages/setuptools/command/install.py:34: SetuptoolsDeprecationWarning: setup.py install is deprecated. Use build and pip and other standards-based tools.
  warnings.warn(
---
Finished <<< rqt_topic [1.43s]

```
`SetuptoolsDeprecationWarning: setup.py install is deprecated. Use build and pip and other standards-based tools.`

```python
import setuptools
print(setuptools.__version__)
```

```
sudo pip install setuptools==58.2.0
```
https://answers.ros.org/question/396439/setuptoolsdeprecationwarning-setuppy-install-is-deprecated-use-build-and-pip-and-other-standards-based-tools/


## roscd
我需要roscd
ros2的roscd到哪裡去了
https://docs.ros.org/en/humble/Tutorials/Beginner-Client-Libraries/Colcon-Tutorial.html#setup-colcon-cd

現在變成`colcon_cd`了

```shell
echo "source /usr/share/colcon_cd/function/colcon_cd.sh" >> ~/.bashrc
echo "export _colcon_cd_root=/opt/ros/humble/" >> ~/.bashrc
```

命令 `colcon_cd` 允許您快速將 shell 的當前工作目錄更改為包的目錄。例如，`colcon_cd <some_ros_package>` 會很快將您帶到目錄 ~/ros2_install/src/some_ros_package。

根據您安裝 `colcon_cd` 的方式和您的工作區所在的位置，上述說明可能會有所不同，請參閱文檔以獲取更多詳細信息。要在 Linux 和 macOS 中撤消此操作，請找到系統的 shell 啟動腳本並刪除附加的 source 和 export 命令。

### colcon與自動完成

```bash
sudo apt install python3-colcon-common-extensions
```

```bash
# source /usr/share/colcon_argcomplete/hook/colcon-argcomplete.bash
echo "source /usr/share/colcon_argcomplete/hook/colcon-argcomplete.bash" >> ~/.bashrc
```







## MoveIt2
https://www.ncnynl.com/archives/202110/4678.html
https://moveit.picknik.ai/humble/doc/tutorials/tutorials.html
從原代碼編譯有夠久的

### 配置助手

https://zhuanlan.zhihu.com/p/567246503





## 運動學
台大機器人學線上課程
https://www.coursera.org/learn/robotics1/







## rviz的警告訊息
Warning: Ignoring XDG_SESSION_TYPE=wayland on Gnome. Use QT_QPA_PLATFORM=wayland to run on Wayland anyway.

https://blog.csdn.net/qq_37307332/article/details/123328249

```bash
sudo nano /etc/gdm3/custom.conf
#WaylandEnable=false 移除駐節#
重開機
```

## ros2 看程序包之中有多少執行檔

如果想看`turtlesim`程序包有多少個執行檔

```shell
ros2 pkg executables turtlesim
```

```bas
turtlesim draw_square
turtlesim mimic
turtlesim turtle_teleop_key
turtlesim turtlesim_node
```

> `turtlesim`程序包可以這樣安裝
>
> `sudo apt install ros-humble-turtlesim` 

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