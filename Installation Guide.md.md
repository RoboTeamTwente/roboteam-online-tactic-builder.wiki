<<< INSTALLING REQUIRED SOFTWARE >>>

sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'

sudo apt-key adv --keyserver hkp://ha.pool.sks-keyservers.net:80 --recv-key 421C365BD9FF1F717815A3895523BAEEB01FA116

sudo apt-get update

sudo apt install python3 python3-pip ros-kinetic-desktop python-rosinstall python-rosinstall-generator python-wstool build-essential libsdl2-2.0-0 libsdl2-dev libqt4-dev qt5-default libboost-all-dev ros-kinetic-uuid-msgs ros-kinetic-joy protobuf-c-compiler protobuf-compiler python-subprocess32 python-protobuf ros-kinetic-unique-id ros-kinetic-uuid-msgs git build-essential cmake libqt4-dev libgl1-mesa-dev libglu1-mesa-dev libprotobuf-dev protobuf-compiler libode-dev libboost-dev

sudo rosdep init
rosdep update

echo "source /opt/ros/kinetic/setup.bash" >> ~/.bashrc
source ~/.bashrc

<<< SETUP ROS WORKSPACE >>>
CURRENT LOCATION = ~/

mkdir -p ~/catkin_ws/src
cd ~/catkin_ws/
catkin_make

echo "source ~/catkin_ws/devel/setup.bash" >> ~/.bashrc
source ~/.bashrc

<<< PULLING ROBOTEAM SOFTWARE >>>
CURRENT LOCATION = ~/catkin_ws/

cd src
git clone https://github.com/RoboteamTwente/roboteam_sync.git
sudo pip3 install gitpython pygithub
cp roboteam_sync/rts.py ..
cd ..

./rts.py get
Press enter when asked for SSH or HTTPS

<<< SWITCH TO THE RIGHT BRANCHES >>>
CURRENT LOCATION = ~/catkin_ws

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

<<< ADJUST TACTICS >>>
CURRENT LOCATION = ~/catkin_ws/src/roboteam_tactics

cd src/trees/projects
sed -i 's/emiel/tactics/g' CMakeLists.txt
cat >> rtt_tactics.b3

Then paste the following and press enter
Now press CTRL-C to save and quit:
{"data": {"trees": [{"root": "05d86396-986a-42bd-b1b9-5c47e1d94e62", "title": "root", "nodes": {"05d86396-986a-42bd-b1b9-5c47e1d94e62": {"parameters": {}, "properties": {"yGoal": 1, "xGoal": 1}, "name": "GoToPos", "title": "GoToPos_0", "description": "", "display": {"y": 0, "x": 288}, "id": "05d86396-986a-42bd-b1b9-5c47e1d94e62"}}}]}}


cd ../../../launch_files
cat >> KeeperVsGUITactic.launch

Then paste the following and press enter
Press CTRL-C to save and quit:
<launch>

	<group ns="blue">
    	<node pkg="roboteam_tactics" type="TestX" args="rtt_tactics/root ROBOT_ID=0" name="$(anon TestX)" />
	</group>

	<group ns="yellow">
    	<node pkg="roboteam_tactics" type="TestX" args="rtt_jim/KeeperRole ROBOT_ID=0" name="$(anon TestX)" />
	</group>
    
    
</launch>

<<< FIRST CATKIN MAKE >>>
CURRENT LOCATION = ~/catkin_ws/src/roboteam_tactics/launch_files

cd ../../..
catkin_make && catkin_make

<<< PULLING GRSIM >>>
CURRENT LOCATION = ~/catkin_ws/

cd /tmp
git clone https://github.com/szi/vartypes.git
cd vartypes
mkdir build
cd build
cmake ..
make
sudo make install

cd ~/catkin_ws/
git clone https://github.com/RoboTeamTwente/grSim.git
cd grSim
git fetch && git checkout rtts-sim-listener
mkdir build
cd build
cmake ..
make

cat >> ~/.grsim.xml

Then paste the following and press enter
Press CTRL-C to save and quit:


<<< PULLING PROJECT CODE >>>
CURRENT LOCATION = ~/catkin_ws/grSim/build

cd ../..
wget http://download.redis.io/redis-stable.tar.gz
tar xvzf redis-stable.tar.gz
cd redis-stable
make
sudo make install

cd ~/catkin_ws/
git clone https://<<<USERNAME>>>@bitbucket.org/RoboSupportTeam/roboteam-tactic-builder.git
Enter the password belonging to the username entered above

cd roboteam-tactic-builder
pip3 install -r requirements.txt

<<< FINAL NOTES >>>
To make life easier:
echo "alias python=python3" >> ~/.bashrc
echo "alias pip=pip3" >> ~/.bashrc
echo "alias rtts='cd ~/catkin_ws/roboteam-tactic-builder/websimulator/'" >> ~/.bashrc

<<< HOW TO RUN >>>
Open these commands in 5 different terminal windows

roslaunch roboteam_tactics TwoTeams.launch
rtts && redis-server
rtts && python manage.py runserver
rtts && python manage.py runworker simulator
rtts && python manage.py runworker listener