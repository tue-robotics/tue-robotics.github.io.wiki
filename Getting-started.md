Our robots, [AMIGO](http://roboticopenplatform.org/wiki/AMIGO) and [SERGIO](http://roboticopenplatform.org/wiki/Main_Page#SERGIO) run using ROS. We run ROS on top of Ubuntu Linux. 

1. To get started, install your laptop with [Ubuntu 14.04 64-bit](https://uec-images.ubuntu.com/releases/14.04/release/)
2. Once that is done, you can install [ROS Indigo on your Ubuntu system](http://wiki.ros.org/indigo/Installation/Ubuntu). 
3. If this is your first time using ROS, its good to try out some of the [tutorials on ROS](http://wiki.ros.org/). 
4. If you are comfortable with ROS, then it's time to install our software. For that we have a big script: 
```bash
source <(wget -O- https://raw.githubusercontent.com/tue-robotics/tue-env/master/installer/scripts/bootstrap-ros-indigo)
tue-get install tue-dev
source ~/.bashrc
```

This script installs everything you need, from various tools like git and terminator to most of our ROS packages. 