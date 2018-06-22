# ARDrone and Autopiloting

The ARDrone comes with an [API/SDK](https://jpchanson.github.io/ARdrone/ParrotDevGuide.pdf) that enables one to remotely command it.  It has been extended through the creation of a [wrapper API, ARDrone Autonomy,](https://ardrone-autonomy.readthedocs.io/) with ROS support, which means that roboticists or hacking enthusiasts can interface with the AR Drone family.  Unfortunately, this control is through wifi and therefore quite laggy. Nevertheless, the good folk over at TUM have gotten [vision-based closed loop control working](http://wiki.ros.org/tum_ardrone). 

# Lower level programming and software overrides.

It is possible to cross-compile for the ARDrone, as noted in a [blog](https://hassannadeem.com/blog/2015/04/28/how-to-cross-compile-for-ar-drone/) and as detailed in the paparazzi wiki for compiling the [base on-board program](https://wiki.paparazziuav.org/wiki/AR_Drone_2#Installation) and for compiling [custom firmware](https://wiki.paparazziuav.org/wiki/AR_Drone_2#Custom_firmware) though the details are light.  