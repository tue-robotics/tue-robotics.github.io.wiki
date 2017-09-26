# Free mode
* Logon to amigo2: ```sshamigo2```
* On amigo2, start the free mode: ```amigo-free-mode```
* On your own pc, connect to the roscore that is running on amigo1: ```amigo-core```
* Now you can drive around

# GMapping
* ToDo

# Challenges
* ToDo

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