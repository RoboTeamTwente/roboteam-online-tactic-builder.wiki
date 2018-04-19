# Installation guide #

## Installing required software ##

First install the required software and initialize ros.


```
#!bash


sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'

sudo apt-key adv --keyserver hkp://ha.pool.sks-keyservers.net:80 --recv-key 421C365BD9FF1F717815A3895523BAEEB01FA116

sudo apt-get update

sudo apt install python3 python3-pip ros-kinetic-desktop python-rosinstall python-rosinstall-generator python-wstool build-essential libsdl2-2.0-0 libsdl2-dev libqt4-dev qt5-default libboost-all-dev ros-kinetic-uuid-msgs ros-kinetic-joy protobuf-c-compiler protobuf-compiler python-subprocess32 python-protobuf ros-kinetic-unique-id ros-kinetic-uuid-msgs git build-essential cmake libqt4-dev libgl1-mesa-dev libglu1-mesa-dev libprotobuf-dev protobuf-compiler libode-dev libboost-dev

sudo rosdep init
rosdep update

echo "source /opt/ros/kinetic/setup.bash" >> ~/.bashrc
source ~/.bashrc
```


## Setup ros workspace ##
### Current location = ~/ ###


Create a catkin workspace. 

```
#!bash

mkdir -p ~/catkin_ws/src
cd ~/catkin_ws/
catkin_make

echo "source ~/catkin_ws/devel/setup.bash" >> ~/.bashrc
source ~/.bashrc
```


## Pulling RoboTeam software ##
### Current location = ~/catkin_ws/ ###

Sync the roboteam software.

```
#!bash

cd src
git clone https://github.com/RoboteamTwente/roboteam_sync.git
sudo pip3 install gitpython pygithub
cp roboteam_sync/rts.py ..
cd ..

./rts.py get
```

Press enter when asked for SSH or HTTPS

## Switch to the right branches ##
### Current location = ~/catkin_ws ###


Switch to the branches from which this project started.

```
#!bash

cd src/roboteam_input
git checkout ad9a558
cd .. && cd roboteam_msgs && git checkout d8d2fdf
cd .. && cd roboteam_robothub && git checkout 9d90381
cd .. && cd roboteam_rqt_view && git checkout 9ffce04
cd .. && cd roboteam_sync && git checkout a9076b6
cd .. && cd roboteam_utils && git checkout 5ba79f7
cd .. && cd roboteam_vision && git checkout d16714b
cd .. && cd roboteam_world && git checkout 5ff1ea7
cd .. && cd roboteam_tactics && git checkout 7d7814e
```


## Adjust tactics #
### Current location = ~/catkin_ws/src/roboteam_tactics ##


Make sure the new tactics are build by telling catkin to build it.

```
#!bash

cd src/trees/projects 
sed -i 's/emiel/tactics/g' CMakeLists.txt
cat >> rtt_tactics.b3
```


Then paste the following and press enter
Now press CTRL-C to save and quit:


```
#!json

{"data": {"trees": [{"root": "05d86396-986a-42bd-b1b9-5c47e1d94e62", "title": "root", "nodes": {"05d86396-986a-42bd-b1b9-5c47e1d94e62": {"parameters": {}, "properties": {"yGoal": 1, "xGoal": 1}, "name": "GoToPos", "title": "GoToPos_0", "description": "", "display": {"y": 0, "x": 288}, "id": "05d86396-986a-42bd-b1b9-5c47e1d94e62"}}}]}}
```


Now enable the launch file which plays a 1v1 situation.

```
#!bash

cd ../../../launch_files
cat >> KeeperVsGUITactic.launch
```


Then paste the following and press enter
Press CTRL-C to save and quit:


```
#!xml

<launch>
	<group ns="blue">
    	<node pkg="roboteam_tactics" type="TestX" args="rtt_tactics/root ROBOT_ID=0" name="$(anon TestX)"/>
	</group>

	<group ns="yellow">
    	<node pkg="roboteam_tactics" type="TestX" args="rtt_jim/KeeperRole ROBOT_ID=0" name="$(anon TestX)"/>
	</group>
</launch>

```

## First catkin make #
### Current location = ~/catkin_ws/src/roboteam_tactics/launch_files ##

Catkin make the project twice. The second one is necessary as the first one only initializes the build files.

```
#!bash

cd ../../..
catkin_make && catkin_make
```


## Pulling grsim #
### Current location = ~/catkin_ws/ ##

First we install the required vartypes.

```
#!bash

cd /tmp
git clone https://github.com/szi/vartypes.git
cd vartypes
mkdir build
cd build
cmake ..
make
sudo make install
```

Then we install grsim.


```
#!bash

cd ~/catkin_ws/
git clone https://github.com/RoboTeamTwente/grSim.git
cd grSim
git fetch && git checkout rtts-sim-listener
mkdir build
cd build
cmake ..
make

cat >> ~/.grsim.xml
```


Then paste the following and press enter
Press CTRL-C to save and quit:


```
#!xml

﻿<?xml version="1,0" encoding="utf-8"?>
<VarXML>
	<VarList name="Geometry">
		<VarList name="Field">
			<VarDouble name="Line Thickness" minval="" maxval="">
				0,01
			</VarDouble>
			<VarDouble name="Length" minval="" maxval="">
				9
			</VarDouble>
			<VarDouble name="Width" minval="" maxval="">
				6
			</VarDouble>
			<VarDouble name="Radius" minval="" maxval="">
				0,5
			</VarDouble>
			<VarDouble name="Free Kick Distanse From Defense Area" minval="" maxval="">
				0,7
			</VarDouble>
			<VarDouble name="Penalty width" minval="" maxval="">
				2,4
			</VarDouble>
			<VarDouble name="Penalty depth" minval="" maxval="">
				1,2
			</VarDouble>
			<VarDouble name="Penalty point" minval="" maxval="">
				0,95
			</VarDouble>
			<VarDouble name="Margin" minval="" maxval="">
				0,25
			</VarDouble>
			<VarDouble name="Referee margin" minval="" maxval="">
				0,455
			</VarDouble>
			<VarDouble name="Wall thickness" minval="" maxval="">
				0,05
			</VarDouble>
			<VarDouble name="Goal thickness" minval="" maxval="">
				0,02
			</VarDouble>
			<VarDouble name="Goal depth" minval="" maxval="">
				0,2
			</VarDouble>
			<VarDouble name="Goal width" minval="" maxval="">
				1
			</VarDouble>
			<VarDouble name="Goal height" minval="" maxval="">
				0,16
			</VarDouble>
			<VarDouble name="Defense Radius" minval="" maxval="">
				1
			</VarDouble>
			<VarDouble name="Defense Stretch" minval="" maxval="">
				0,5
			</VarDouble>
			<VarDouble name="Penalty radius" minval="" maxval="">
				0,5
			</VarDouble>
			<VarDouble name="Penalty line length" minval="" maxval="">
				0,35
			</VarDouble>
		</VarList>
		<VarList name="Ball">
			<VarDouble name="Radius" minval="" maxval="">
				0,0215
			</VarDouble>
		</VarList>
		<VarStringEnum name="Blue Team">
			Parsian
			<VarString name="0">
				Parsian
			</VarString>
			<VarString name="1">
				ParsianNew
			</VarString>
			<VarString name="2">
				RoboIME2012
			</VarString>
			<VarString name="3">
				Parsian
			</VarString>
			<VarString name="4">
				ParsianNew
			</VarString>
			<VarString name="5">
				RoboIME2012
			</VarString>
		</VarStringEnum>
		<VarStringEnum name="Yellow Team">
			Parsian
			<VarString name="0">
				Parsian
			</VarString>
			<VarString name="1">
				ParsianNew
			</VarString>
			<VarString name="2">
				RoboIME2012
			</VarString>
			<VarString name="3">
				Parsian
			</VarString>
			<VarString name="4">
				ParsianNew
			</VarString>
			<VarString name="5">
				RoboIME2012
			</VarString>
		</VarStringEnum>
	</VarList>
	<VarList name="Physics">
		<VarList name="World">
			<VarDouble name="Desired FPS" minval="" maxval="">
				65
			</VarDouble>
			<VarBool name="Synchronize ODE with OpenGL">
				false
			</VarBool>
			<VarDouble name="ODE time step" minval="" maxval="">
				0,016
			</VarDouble>
			<VarDouble name="Gravity" minval="" maxval="">
				9,800000000000001
			</VarDouble>
			<VarBool name="Realtime physics">
				false
			</VarBool>
		</VarList>
		<VarList name="Ball">
			<VarDouble name="Ball mass" minval="" maxval="">
				0,043
			</VarDouble>
			<VarDouble name="Ball-ground friction" minval="" maxval="">
				0,05
			</VarDouble>
			<VarDouble name="Ball-ground slip" minval="" maxval="">
				1
			</VarDouble>
			<VarDouble name="Ball-ground bounce factor" minval="" maxval="">
				0,5
			</VarDouble>
			<VarDouble name="Ball-ground bounce min velocity" minval="" maxval="">
				0,1
			</VarDouble>
			<VarDouble name="Ball linear damping" minval="" maxval="">
				0,004
			</VarDouble>
			<VarDouble name="Ball angular damping" minval="" maxval="">
				0,004
			</VarDouble>
		</VarList>
	</VarList>
	<VarList name="Communication">
		<VarString name="Vision multicast address">
			224.5.23.2
		</VarString>
		<VarInt name="Vision multicast port" minval="" maxval="">
			10036
		</VarInt>
		<VarString name="Rtts multicast address">
			224.5.23.2
		</VarString>
		<VarInt name="Rtts multicast port" minval="" maxval="">
			10037
		</VarInt>
		<VarInt name="Command listen port" minval="" maxval="">
			20011
		</VarInt>
		<VarInt name="Blue Team status send port" minval="" maxval="">
			30011
		</VarInt>
		<VarInt name="Yellow Team status send port" minval="" maxval="">
			30012
		</VarInt>
		<VarInt name="Sending delay (milliseconds)" minval="" maxval="">
			0
		</VarInt>
		<VarInt name="Send geometry every X frames" minval="" maxval="">
			120
		</VarInt>
		<VarList name="Gaussian noise">
			<VarBool name="Noise">
				false
			</VarBool>
			<VarDouble name="Deviation for x values" minval="" maxval="">
				3
			</VarDouble>
			<VarDouble name="Deviation for y values" minval="" maxval="">
				3
			</VarDouble>
			<VarDouble name="Deviation for angle values" minval="" maxval="">
				2
			</VarDouble>
			<VarBool name="Vanishing">
				false
			</VarBool>
		</VarList>
		<VarList name="Vanishing probability">
			<VarDouble name="Blue team" minval="" maxval="">
				0
			</VarDouble>
			<VarDouble name="Yellow team" minval="" maxval="">
				0
			</VarDouble>
			<VarDouble name="Ball" minval="" maxval="">
				0
			</VarDouble>
		</VarList>
	</VarList>
</VarXML>
```

Try launching grsim in order to make sure that it works:


```
#!bash

cd ../bin
./grsim
```

In case it does not work replace all the commas with dots in the configuration file.

```
#!bash
gedit ~/.grsim.xml

```

Afterwards make sure the config file is read only.

```
#!bash

chmod 444 ~/.grsim.xml
```





## Pulling project code #
### Current location = ~/catkin_ws/grSim/build ##

First install redis.


```
#!bash

cd ../..
wget http://download.redis.io/redis-stable.tar.gz
tar xvzf redis-stable.tar.gz
cd redis-stable
make
sudo make install
```


Insert your own username and the password that goes with it to pull the code from bitbucket.
```
#!bash

cd ~/catkin_ws/
git clone https://<<<USERNAME>>>@bitbucket.org/RoboSupportTeam/roboteam-tactic-builder.git
```

Install the required python libraries.

```
#!bash

cd roboteam-tactic-builder
pip3 install -r requirements.txt
```

# Final notes #
To make life easier:

```
#!bash

echo "alias python=python3" >> ~/.bashrc
echo "alias pip=pip3" >> ~/.bashrc
echo "alias rtts='cd ~/catkin_ws/roboteam-tactic-builder/websimulator/'" >> ~/.bashrc
```


## How to run #
Open these commands in 5 different terminal windows


```
#!bash

roslaunch roboteam_tactics TwoTeams.launch
rtts && redis-server
rtts && python manage.py runserver
rtts && python manage.py runworker simulator
rtts && python manage.py runworker listener
```