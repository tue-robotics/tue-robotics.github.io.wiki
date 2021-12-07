To start the hardware of HERO, please refer [here](https://github.com/tue-robotics/tue-robotics.github.io/wiki/Starting-up-and-shutting-down-HERO)
As is mentioned [here](https://github.com/tue-robotics/tue-robotics.github.io/wiki/Starting-up-and-shutting-down-AMIGO), a lot of software is started on AMIGO upon boot. Nevertheless, for both robots the software described is not sufficient to have the robot operating autonomously.

The world model, localization and navigation modules etc. enabling this are started in a single launch file that is commonly (and incorrectly) referred to as 'middleware'. There are three launch files that are relevant for demo purposes (see [amigo_bringup](https://github.com/tue-robotics/amigo_bringup/tree/master/launch/state_machines) and [hero_bringup](https://github.com/tue-robotics/hero_bringup/tree/master/launch/state_machines)):
* free_mode.launch: this launches ED with localization. Therefore it relies on the environment in which this is used. default is the Testlab.
* demo_intern.launch: launches ED with localization but with the RoboCup plugin. The furniture objects that are present in the 'robotics_testlabs' environment can be swiped into the world model.
* demo_extern.launch: launches gmapping and ED without localization but with the RoboCup plugin. The furniture objects that are typically taken to external demos can be swiped into the world model.

Now you can do stuff using the [user interfaces](https://github.com/tue-robotics/tue-robotics.github.io/wiki/user-interfaces)


<!--
= Introduction =
In this section is described how to start the midde-level control software of AMIGO. This tutorial assumes you succesfully completed the tutorial [[Starting_Up_AMIGO|Starting up AMIGO]].

= Starting the middleware =
It is possible to drive around in a known environment, i.e., with a map, and in an unknown environment. Do the following for a known environment (when you already have a map)
# Login to amigo1: <pre>sshamigo1</pre>
# Start up middleware: <pre>roslaunch amigo_launch_files middleware.launch</pre>
Alternatively, one could start this using the alias:
 amiddle

For visualization, rviz should be started:
 amigo-core
 rviz-[robot]
where [robot] is replaced by either amigo or sergio

= Starting the middleware using gmapping =
If the environment is unknown, gmapping can be used to do SLAM (more info at [http://www.ros.org/wiki/gmapping gmapping]). To start the middleware with gmapping:
# Login to amigo1: <pre>sshamigo1</pre>
# Start up middleware: <pre>roslaunch amigo_launch_files middleware.launch gmapping:=true</pre>
Similar to the above, rviz should be started:
 amigo-core
 rviz-[robot]

= Troubleshooting =
If rviz gives a segmentation fault, remove the display config:
 rm ~/.rviz/display_config

Now, rviz should startup again but the config should be loaded by "File", "Open config", choosing the default option (path?) and subsequently selecting whatever you want to show.

When this doesn't help when you get RViz trouble, look at: [[ What_if_Rviz_crashes_with_a_segmentation_fault_at_startup%3F ]]
-->
