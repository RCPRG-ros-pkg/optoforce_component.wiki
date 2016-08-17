Welcome to the optoforce_component wiki!

To setup and compile the workspace download and run the script
[barrett_hand_hw.sh](https://raw.githubusercontent.com/RCPRG-ros-pkg/RCPRG_rosinstall/master/barrett_hand_hw.sh).

It creates two workspaces: *underlay_isolated* and *underlay* in a specified directory.

If needed create the interface:

```
sudo ip link set can0 type can bitrate 1000000 && ifconfig can0 up
```

To run an example script in a new deployer run:

```
roslaunch barrett_hand_controller single_hand_optoforce.launch
```
