# Hardware overview

HERO is the domestic service robot of Tech United @Home at Eindhoven University of Technology. It is a standard Toyota Human Support Robot (HSR): a compact mobile manipulator with a round omni-directional base, a lifting arm with a two-finger gripper, and a head with cameras and a display. The team named it HERO to link it to its earlier domestic service robots AMIGO and SERGIO.

HERO competed until now in the RoboCup @Home Domestic Standard Platform League (DSPL), where every team uses the same HSR hardware, so teams differ only in software. Tech United won the DSPL world championship in 2019 and 2022.

![HERO in the TU/e robotics lab, front view](../assets/images/hero.jpg)
<img width="4000" height="6000" alt="DSC03300" src="https://github.com/user-attachments/assets/f93ca3ca-2fa1-44fd-a92f-42bd09a7a107" />


    Because HERO is an unmodified standard HSR, Toyota's figures apply to it directly. Exact values that depend on the individual robot (CPU model, joint limits, camera calibration and so on) are read from the robot itself; the section [Reading exact values from the robot](#reading-exact-values-from-the-robot) gives the command for each one.

## System at a glance

HERO has one onboard computer. It talks to the sensors, to the motors in the base, torso, arm and head, and over the network to the team laptop that runs the heavy software.

```mermaid
flowchart LR
  lap["Official standard laptop"]
  sw(("Gigabit Ethernet switch<br/>and Wi-Fi adapter"))
  spk["USB power speaker"]

  subgraph hero["HERO (Toyota HSR)"]
    pc["Onboard computer<br/>Intel CPU + NVIDIA GPU<br/>Ubuntu 20.04, ROS Noetic"]

    subgraph head["Head"]
      rgbd["RGB-D camera"]
      stereo["Stereo camera"]
      wide["Wide-angle camera"]
      mic["Microphone array"]
      disp["Head display"]
    end

    subgraph hand["Hand and wrist"]
      hcam["Hand wide-angle camera"]
      ft["Force sensor"]
      grip["Gripper"]
    end

    subgraph base["Base"]
      laser["Laser range finder"]
      imu["6-axis IMU"]
      wheels["Omni-directional drive"]
      estop["Emergency stop"]
    end

    arm["Arm, torso lift,<br/>head pan and tilt"]
  end

  rgbd --> pc
  stereo --> pc
  wide --> pc
  mic --> pc
  hcam --> pc
  ft --> pc
  laser --> pc
  imu --> pc
  pc --> wheels
  pc --> arm
  pc --> grip
  pc --> disp
  pc <--> sw
  sw <--> lap
  spk -.-> lap
```

## Robot specifications

Toyota's published values for the HSR. 

| Item | Value |
| ---- | ----- |
| Body diameter | 430 mm |
| Body height | 1005 mm, up to 1350 mm when extended |
| Weight | about 37 kg |
| Arm length | about 600 mm |
| Shoulder height | 340 mm to 1030 mm (the travel of the lift) |
| Gripper load | objects up to 1.2 kg and up to 130 mm wide |
| Maximum speed | 0.8 km/h |
| Obstacles the base can cross | height differences up to 5 mm, inclines up to 5° |
| Degrees of freedom for manipulation and driving | 8: base 3, arm 4, torso lift 1 |
| Motors | 11: the 8 above plus 2 for the head (pan and tilt) and 1 for the gripper |
| Power | lithium-ion battery |
| Operating system | Ubuntu 20.04 LTS Server |
| Middleware | ROS Noetic |

What this means in practice:

- A 1.2 kg load limit and a 130 mm opening put large bottles and full mugs near the edge of what HERO can pick up.
- The 5 mm step limit means door thresholds and cable covers can stop the robot.
- At 0.8 km/h, long routes take time, so navigation plans should avoid unnecessary detours.

## Computers and network

### Onboard computer

HERO has one onboard computer with an Intel CPU and an NVIDIA GPU. It runs Ubuntu 20.04 LTS Server with ROS Noetic. Expansion ports are USB, VGA, serial, power, auxiliary emergency stop and LAN. The team's GPU-based perception (object, face and pose recognition) is being moved to PyTorch 2.1 with TensorRT.

### External devices

| Device | Role |
| ------ | ---- |
| Official standard laptop | Runs software that does not run on the robot, and is the operator's interface to HERO |
| USB power speaker | Plays the robot's speech |
| Gigabit Ethernet switch | Wired link between the laptop and the robot |
| Wi-Fi adapter | Wireless link |

```mermaid
flowchart LR
  lap["Official standard laptop"]
  sw["Gigabit Ethernet switch"]
  wifi["Wi-Fi adapter"]
  hero["HERO onboard computer<br/>ROS Noetic"]

  lap <--> sw
  lap <--> wifi
  sw <--> hero
  wifi <--> hero
```

ROS 1 uses a single ROS master, and every computer that should see the robot's topics must point to it (`ROS_MASTER_URI`, `ROS_IP`). Check which machine hosts the master with `echo $ROS_MASTER_URI`.

## Sensors

### Head

The head carries four sensing devices (Toyota; the RGB-D camera is an Asus Xtion PRO Live):

| Device | Purpose |
| ------ | ------- |
| RGB-D camera | Colour image plus depth. Used by Tech United for object detection, segmentation, people recognition and updating the 3D world model (ED) |
| Stereo camera | Second source of depth |
| Wide-angle camera | Wide view of the scene |
| Microphone array | Sound input |

Tech United's world model, the Environment Descriptor (ED), uses the RGB-D camera in two ways: a *Segment* service that picks out unknown objects on or in furniture, and a *FitModel* service that fits a known model of a table or chair to the depth data to keep semi-static furniture up to date. (The ED plugin is called the "kinect plugin" for historical reasons; it works with any RGB-D camera.) People are detected from the same camera with OpenPose and OpenFace, then re-projected into 3D as skeletons.

### Hand camera and force sensor

The hand has its own wide-angle camera, and the wrist has a force sensor. The force sensor measures how hard the arm pushes or pulls, which is what lets HERO notice that it has touched something or that an object is being handed over.

### Laser range finder and IMU

The base has a planar laser range finder and a 6-axis IMU. The base also has a sensor for magnetic tape (used to mark boundaries) and a bumper sensor. The team uses the laser for:

- **Localization**: AMCL (Monte Carlo localization) against a 2D render of the ED world model.
- **Navigation**: the occupancy grid derived from ED, with a custom A\* global planner and a modified ROS DWA local planner.
- **Mapping**: Gmapping for SLAM.
- **People tracking**: the ED laser plugin tracks 2D laser clusters, which is used to follow dynamic obstacles such as humans.

### Display, speaker and microphone

The head display is pre-integrated in the Toyota HSR. Tech United drives it with the [hero-display](https://github.com/tue-robotics/hero-display) package:

- By default it shows the Tech United @Home logo.
- While the robot speaks, it shows the spoken text.
- While the robot listens, it shows a spinner with a microphone image.
- It can also show live images for specific tasks.

Speech output uses Toyota's text-to-speech through the USB power speaker. Speech input uses Picovoice with feature context-free grammars, loaded lazily per challenge.

## Actuators and joints

HERO has a mobile base, a lifting arm column, a four-joint arm and wrist, a head that pans and tilts, and a gripper.

```mermaid
flowchart TD
  base["Omni-directional base<br/>3 DoF: x, y, rotation"]
  torso["Torso lift<br/>arm_lift_joint"]
  head["Head<br/>head_pan_joint<br/>head_tilt_joint"]
  arm["Arm<br/>arm_flex_joint<br/>arm_roll_joint"]
  wrist["Wrist<br/>wrist_flex_joint<br/>wrist_roll_joint"]
  hand["Gripper<br/>hand_motor_joint<br/>+ 2 passive finger joints"]

  base --> torso
  base --> head
  torso --> arm
  arm --> wrist
  wrist --> hand
```

| Joint name | Group | What it does |
| ---------- | ----- | ------------ |
| `base_l_drive_wheel_joint`, `base_r_drive_wheel_joint` | Base | The two driven wheels |
| `arm_lift_joint` | Torso | Raises and lowers the arm (a sliding joint, so limits are in metres) |
| `arm_flex_joint` | Arm | Bends the arm up and down at the shoulder |
| `arm_roll_joint` | Arm | Rotates the arm around its long axis |
| `wrist_flex_joint` | Wrist | Tilts the hand up and down |
| `wrist_roll_joint` | Wrist | Rotates the hand |
| `head_pan_joint` | Head | Turns the head left and right |
| `head_tilt_joint` | Head | Tilts the head up and down |
| `hand_motor_joint` | Gripper | Opens and closes the gripper |
| `hand_l_spring_proximal_joint`, `hand_r_spring_proximal_joint` | Gripper | Passive finger joints that follow the motor |

Toyota counts the arm as four joints (`arm_flex`, `arm_roll`, `wrist_flex`, `wrist_roll`) and the torso lift separately, which is where the "arm 4, torso 1" in the specification table comes from. Together with the base's 3 DoF that gives the 8 DoF for driving and manipulation.

### How the team moves the arm

Arm motion is planned with MoveIt!. Grasping works like this:

1. A Python executive picks a target entity in ED.
2. A grasp-pose node uses the object's position and shape in ED to compute the best grasp, as a vector relative to the robot.
3. MoveIt! plans a joint trajectory, using the ED world model for collision avoidance.
4. A reference interpolator and the controllers execute it on the physical robot (or on the simulated robot in Gazebo).

Placing works the same way, except that ED is queried first for an empty placement pose.

### Joint limits, joint state and URDF

The joint limits are defined in the HSR robot description (URDF), published by Toyota as the `hsr_description` ROS package (default model `hsrb4s`) and installed on the robot together with the other Toyota HSR packages. The URDF on the robot is the single source of truth for limits, so copy values from it rather than from another document. In ROS the limits are in radians (metres for the lift); convert to degrees only for display.

Joint positions, velocities and efforts are published by the HSR driver on its joint state topic, and the command interfaces are the `hsrb` trajectory controllers (base velocity, head trajectory, arm trajectory, gripper). Topic names and message types belong on the [ROS interfaces](ros-interfaces.md) page.

## Power and battery

HERO is powered by a lithium-ion battery. Capacity, runtime and charger details are specific to the battery pack on the robot and are printed on the pack and charger; battery state is read from the robot as described in the table at the bottom of this page.

## Safety

HERO moves in rooms with people, so the safety hardware is the first thing a new team member should learn.

- The base has an emergency stop switch. Press it to cut motor power. The HSR also has an auxiliary emergency stop port for connecting an external switch.
- The base is small (430 mm) and slow (0.8 km/h at most), and its maximum load at the gripper is 1.2 kg, which limits how much harm a mistake can do.
- Recommended practice for every test: keep one person within reach of the emergency stop while the robot moves, and keep the area around the robot clear of people who are not part of the test.

## Software running on HERO

The hardware above is standard; what makes HERO Tech United's robot is the software. Everything below is open source at [github.com/tue-robotics](https://github.com/tue-robotics) (TDP 2024, Table 1).

| Function | Software |
| -------- | -------- |
| Operating system | Ubuntu 20.04 LTS Server |
| Middleware | ROS Noetic |
| Simulation | Gazebo |
| World model | Environment Descriptor (ED), custom |
| Localization | Monte Carlo localization using ED (`ed_localization`) |
| SLAM | Gmapping |
| Navigation | `cb_base_navigation`; global custom A\* planner, local modified ROS DWA planner |
| Arm navigation | MoveIt! |
| Object recognition | Inception-based custom DNN (TensorFlow), moving to YOLOv8 |
| People recognition | OpenPose and OpenFace based pipeline, with 3D skeletons and posture heuristics |
| Face recognition | OpenFace, moving to FaceNet |
| Speech recognition | Picovoice with context-free grammars |
| Speech synthesis | Toyota text-to-speech |
| Task executors | SMACH |
| Human-robot interfaces | Web GUI, Telegram interface with custom keyboard, conversation engine, head display |

## Reading exact values from the robot

Values that belong to the individual robot are read from it, not typed into documents, so they cannot go stale. Run these on the robot or over SSH.

| What | Command |
| ---- | ------- |
| CPU model and cores | `lscpu` |
| RAM | `free -h` |
| Disk | `df -h /` |
| OS and kernel | `lsb_release -a` and `uname -r` |
| GPU | `nvidia-smi` |
| Network interfaces and addresses | `ip -br addr` |
| USB devices | `lsusb` |
| ROS distribution | `echo $ROS_DISTRO` |
| ROS master in use | `echo $ROS_MASTER_URI` |
| List of topics | `rostopic list` |
| Publishing rate of a topic | `rostopic hz <topic>` |
| Message type and publishers of a topic | `rostopic info <topic>` |
| Camera resolution and intrinsics | `rostopic echo -n 1 <camera_info topic>` |
| Joint names and order | `rostopic echo -n 1 <joint state topic>` |
| Joint limits | `rosparam get /robot_description` and read the `<limit>` entries |
| Battery state | `rostopic echo -n 1 <battery topic>` (find it with `rostopic list \| grep -i batt`) |

## Further reading

- [Toyota HSR overview and specifications](https://global.toyota/en/detail/8709541)
- [Yamamoto et al., *Human Support Robot (HSR)*, SIGGRAPH 2018](https://history.siggraph.org/wp-content/uploads/2022/04/2018-12-Yamamoto_HumanSupportRobot.pdf)
- [Tech United @Home team description paper for RoboCup 2019](https://link.springer.com/chapter/10.1007/978-3-030-35699-6_43)
- [Tech United on GitHub](https://github.com/tue-robotics), the [Tech United website](https://techunited.nl) and the [Robotic Open Platform](http://www.roboticopenplatform.org)
