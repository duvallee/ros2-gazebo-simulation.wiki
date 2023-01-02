# ROS2 URDF 시뮬레이션
ROS2 URDF 시뮬레이션을 하기 위해서는 먼저 우분투(20.04.x) 버전이 설치된 컴퓨터가 필요 합니다. 우분투가 설치된 컴퓨터에 ROS2-foxy 버전을 설치합니다.
* [ROS2-foxy 설치](https://duvallee.tistory.com/9)

설치가 되었다면 ROS2 URDF 시뮬레이션을 위해서 작업공간(workspace)을 만들어야 합니다.
* [ROS2 작업공간(workspace) 만들기](https://duvallee.tistory.com/10)
* [ROS 작업공간(workspace) 만들기 예제 다운로드](https://github.com/duvallee/ros2-gazebo-simulation/archive/refs/tags/ros2_urdf_simulation_workspace.zip)

실행은 다음과 같이 터미널 창에서 실행을 합니다.
\$$ ros2 launch manipulator manipulator.launch.py

![screenshot](https://user-images.githubusercontent.com/6201935/210193167-78549a7f-6959-41dd-ab90-45a71fc8bd9c.png)

