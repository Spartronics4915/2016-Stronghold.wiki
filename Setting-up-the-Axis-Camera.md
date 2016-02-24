Reset the camera by unplugging, hold down the reset button, plug back in while holding reset button, this resets its IP address to 192.168.0.90

Go to that webpage to configure it, to set the name and IP to our official team number.

Vision  team can get axis camera functioning  now.  This coupled with a "photonic cannon" (ie flashlight) may make a sufficient guide for a human-based shooting solution.

* https://wpilib.screenstepslive.com/s/3120/m/8559/l/89729-configuring-an-axis-camera
* Access  via:  root, passwd: admin
* Added user: FRC, password: FRC
* Configured for DHCP connection

Axis-Camera Tool: On a computer with the driver station installed go to C:/ProgramFiles(X86)/National Instruments/Labview/Axiscamerasetup

Renamed to axis-camera4915 following: 

http://wpilib.screenstepslive.com/s/4485/m/24194/l/320463-using-the-axis-camera-at-single-network-even

Renaming the axis camera to axis-camera4915:
Find the ip for the access camera and inter it into a web browser. then go to "Setup --> System Options --> Networking -->  TCP/IP --> Advanced" and change the host name to "axis-camera4915"

Camera 2(For Robot 1):
IP Address is "10.49.15.97" and mDNS is unknown/not working
Settings are 30% Compression and 240p.

Camera 1(For Robot 2): 
IP Address is "10.49.15.11" and mDNS is "axis-camera4915" 
Settings are 30% Compression and 240p.