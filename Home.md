ros2 topic pub /subscriber_diy std_msgs/Int32 "data: 28" -t 1

ros2 topic echo xxx

sudo docker run -it --rm -v /dev:/dev --privileged --net=host microros/micro-ros-agent:humble serial --dev /dev/ttyACM0 -b 115200