Our Contact for Sponsorship: - Jennifer Deauville  (jdeauville@nvidia.com)

- NVIDIA logo and guidelines https://drive.google.com/open?id=0B3hjyFjTc53rQmZnNjlIZnVWcTg
- Developer site: Jetson Embedded Platform  https://developer.nvidia.com/embedded-computing
- Tutorials (OpenCV, VisionWorks, Developer Tools) https://developer.nvidia.com/embedded/learn/tutorials
- Jetson & Embedded Systems Forum  https://devtalk.nvidia.com/default/board/139/embedded-systems/
- NVIDIA Embedded Systems webpage http://www.nvidia.com/object/embedded-systems.html
- Jetson TX1 Developer Kit http://www.nvidia.com/object/jetson-tx1-dev-kit.html
- Jetson TX1 EDU Discount Application Page http://www.nvidia.com/object/edu-discount.html
 
------------------------------------

To initialize a new jetson board: (see [jetson tk1 user guide](http://developer.download.nvidia.com/embedded/jetson/TK1/docs/2_GetStart/Jeston_TK1_User_Guide.pdf))

1. plugin ethernet (dhcp), hdmi, keyboard, mouse
1. plugin power
1. check release in /etc/nvs_tegra_releease and run 'df -h'
    * if release is less than 21, flash os
    * if disk size is less than 14G, flash os (see jetpack, below)
1. run 'sudo $HOME/NVIDIA_INSTALLER/installer.sh'
1. reboot  (should log into GUI as user ubuntu)
1. only update after a variety of cleanups are performed (see [wiki newboard setup] (http://elinux.org/Jetson_TK1#Setting_up_a_new_board))
    1. skip eMMC step (full flash is already available)
    1. skip apt-get hold step (seems to have been resolved)
    1. sudo apt-add-repository universe
    1. sudo apt-get update
    1. sudo apt-get install git
    1. sudo apt-get install bash-completion command-not-found
    1. gsettings set com.canonical.Unity.Lenses disabled-scopes "['more_suggestions-amazon.scope', \
    'more_suggestions-u1ms.scope', 'more_suggestions-populartracks.scope', 'music-musicstore.scope', \
    'more_suggestions-ebay.scope', 'more_suggestions-ubuntushop.scope', 'more_suggestions-skimlinks.scope']"
1. cleanup desktop
    1. set time zone by clocking on the clock at right of menubar.
    1. eliminate junk (amazon) from dock
    1. add terminal to dock
    2. change desktop background (via right-click), reduce size of dock via Launcher icon size
1. install jetpack for cuda, opencv and visionworks (requires x64 ubuntu host, instructions [here](http://developer.download.nvidia.com/embedded/jetson/TK1/docs/2_GetStart/Jeston_TK1_User_Guide.pdf)). NB: this step can take > 30min.
1. install python binding for opencv: sudo apt-get install libopencv4tegra-python (see [forum thread] (https://devtalk.nvidia.com/default/topic/740390/tegra-jetson-gpu-accleration-in-opencv-))



 