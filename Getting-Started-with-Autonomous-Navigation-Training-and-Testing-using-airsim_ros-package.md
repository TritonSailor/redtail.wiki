This document describes how to get started using Redtail, AirSim, and Ardupilot together for navigation testing and data collection.  AirSim is a plugin for Unreal Engine 4 designed for AI training, that uses the high-end graphical capabilities in the Unreal Engine to provide photorealistic environments suited for robotics training. It is recommended to run the UE4 environments on a Windows machine at this time for best performance.  AirSim also provides a Python and C++ api that is used to interact with the vehicles, or other actors in the UE4 simulations.  The airsim_ros node uses the Python API to connect AirSim to RedTail and Ardurover through ROS.  It should be run on the same device as Redtail.

# Prerequisites

1. Windows or Linux computer with GTX 1070 or better GPU
   RTX 2080 or GTX 1080 SLI suggested for VR.

2. Redtail running on Jetson or host computer.  
   For Jetson Xavier, replace kinetic with melodic in Redtail install script

3. Network connection between Jetson and computer running AirSim simulation

4. Gamepad see list of controllers supported by Redtail

5. Optional HTC Vive

#Installation and Setup

1. Setup Ardupilot on the device that will be running Redtail
  Clone Ardupilot repo from github.  https://github.com/ArduPilot/ardupilot.git
  Run the script at ardupilot/Tools/scripts/install-prereqs-ubuntu.sh  
  Navigate to ardupilot/APMrover2, run sim_vehicle.py in that folder, to compile SITL firmware.

2. Install AirSim from github source.
   Follow the instructions here to clone and install AirSim on the machine that is running Redtail.
   https://github.com/Microsoft/AirSim
   It is not necessary to install UE4. Pre-built binaries of Unreal simulation environments for Windows and Linux
   will be made available.  The AirSim repo has a variety of environments available for Windows, however most aren't
   well suited for working with Redtail.  A forest trails environment made for Redtail is also provided along with 
   the airsim_ros package.  
   
3. Add AirSim PythonClient library to PYTHONPATH
   In your ~/.profile add a line such as 

4. If you are running Redtail on Jetson, in order to use a gamepad, you must have the XPAD kernel module installed. 
   For Jetson Xavier, you may follow these steps to install the kernel module.  
   https://devtalk.nvidia.com/default/topic/1041771/jetson-agx-xavier/custom-kernel-install-problem/

5. Simlink the airsim_ros package to your catkin directory alongside the other Redsim ros nodes. 
   Run catkin_make in your catkin directory, then run source devel/setup.bash and roscd airsim_ros to make 
   sure airsim_ros packages are found by ROS.

#Configuration
1. AirSim has a settings file needs to be configured. The important settings for Redtail are to change the image
  resolution to match what Redtail is expecting, and to configure the IP address AirSim will be listening to.


#