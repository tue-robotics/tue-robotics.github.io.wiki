Our robots, [AMIGO](http://roboticopenplatform.org/wiki/AMIGO) and [SERGIO](http://roboticopenplatform.org/wiki/Main_Page#SERGIO) and [HERO](https://www.toyota-global.com/innovation/partner_robot/robot/) run using ROS. We run ROS on top of Ubuntu Linux. 

Get get started, you can either install our software but that can be a hassle even though we try to make it as easy as we can. If you can get a hold of a computer running our software already, please first see [Make the robot do stuff!](https://github.com/tue-robotics/tue-robotics.github.io/wiki/Getting-started#make-the-robot-do-stuff) below. 

# Get up to speed
If you are a TU/e student, chances are you spent a lot of time with Matlab on Windows. To get to the point where you can contribute to improving our robots, there are a few things to learn from there:
1. Linux, also on the command line. Navigating the file system, executing programs etc, checking network configs etc. 
2. ROS: Follow a few [ROS tutorials](https://wiki.ros.org/ROS/Tutorials) so you know how a ROS node works, roughly how to set one up and to debug one. Figure out what Actions are in ROS, how to call a service etc.
3. [Git](https://www.atlassian.com/git/tutorials), the version control system. We use this extensively to keep track of changes etc. Know how to commit your changes in easily understood chunks and propose a Pull Request with them. 
4. [Python](https://www.python.org) is the programming language used from most of our higher-level decision making software. Know what objects, classes, methods etc are, how to iterate over a collection. 
5. [tue-env](https://github.com/tue-robotics/tue-env#tue-env), which is a collection of linux commandline aliases etc to make working with our software a bit easier. 

# Install our software
1. To get started, install your laptop with [Ubuntu 20.04 64-bit](https://uec-images.ubuntu.com/releases/20.04/release/). If you do not have a dedicated laptop for ubuntu you can create a [dual boot](https://www.itzgeek.com/post/how-to-install-ubuntu-20-04-alongside-with-windows-10-in-dual-boot/) and install ubuntu alongside windows.
2. Once that is done, you can install [ROS Noetic on your Ubuntu system](http://wiki.ros.org/noetic/Installation/Ubuntu). 
3. If this is your first time using ROS, its good to try out some of the [tutorials on ROS](http://wiki.ros.org/). 
4. If you are comfortable with ROS, then it's time to install our software. For that we have a big script: 
```bash
source <(wget -O- https://raw.githubusercontent.com/tue-robotics/tue-env/master/installer/scripts/bootstrap-ros-kinetic)
tue-get install hero-dev
source ~/.bashrc
```

This script installs everything you need, from various tools like git and terminator to most of our ROS packages.

(If you get an error "~/ros/noetic/dev/devel/setup.bash not found"
then run catkin_make manually in "~/ros/noetic/system" and "~/ros/noetic/dev")

Update and build:
```
tue-get update
tue-make
```
# Make the robot do stuff!
Once everything is installed, you should be able to simulate our robots and environment. 
To do so, run the following commands each in a separate terminal (terminator is very handy for this, you can split the windows with <kbd>ctrl</kbd> + <kbd>shift</kbd> + <kbd>O</kbd> and <kbd>ctrl</kbd> + <kbd>shift</kbd> + <kbd>E</kbd> or via right-clicks)

(Replace `hero` with `amigo` if you want to use that robot)
```bash
roscore           # The central ROS server
hero-start       # Run basic Hero software, no autonomy yet
hero-free-mode   # Run autonomy-supporting software
hero-rviz        # RViz is the Ros VIZualization software, to see what the robot (thinks it) is seeing. 
hero-console     # and type hero.<tab> to command Hero's bodyparts directly
robot-console     # and type hero <tab>, e.g "hero inspect the cabinet" and "hero bring the coke to the dinner_table"
``` 
in the RViz window, you can see the robot and give it pose estimates (tell it where it is in the map in case it doesn;t know) and navigation goals (tell it to go somewhere). 

Or, to start a predefined RoboCup@Home challenge:
```bash
roscore
hero-start
hero-challenge-<tab> # e.g. amigo-challenge-storing-groceries
hero-rviz
``` 
There are various challenges, such as "Storing groceries", "Help-me-carry", "Speech and Person Recognition" and a bunch more. Implementations and README-files are at [tue_robocup](https://github.com/tue-robotics/tue_robocup)

When Hero asks something in the simulation, you can reply via the command line
```
hero-hear yes
```
 for example. 

To work with the actual robot please see the tutorials for [starting HERO](https://github.com/tue-robotics/tue-robotics.github.io/wiki/Starting-up-and-shutting-down-HERO) and [experimenting with HERO](https://github.com/tue-robotics/tue-robotics.github.io/wiki/Experimenting-with-HERO)