//Much of this is not relevant after the Change to Static IP's

Goal: to  make  it as easy  as  possible to manage multiple IP  devices on multiple Robots.

Problem:   FRC mandates the use of a particular IP routing scheme and requires a different scheme  for  at-home-use  and  during-competition-use.

Solution:  

1. Enforce conventions within 10.49.15.* network that is consistent across robots
2. Adopt a simple  convention to  distinguish between robots

Conventions:

* WIFI SSID (network names)  are human readable  (eg  Robot1, Robot2, Gaia, Atlas)..
* WIFI LAN is 10.49.15.* for all radios
* RoboRIO  joins  LAN via DHCP  (suggested by FRC) and broadcasts IP  via mDNS.  This name is *crucial* since  it  is the way that we identify where to download robot code to  (and this is obscured by a pref in eclipse).  The FRC-convention for the robot name is roboRIO-4915-FRC.   You can test network functionality by "pinging" this name.  If you have naming problems, but have  a valid IP address, you can update the roboRIO  via it's web-config interface (with a web browser).
* Axis camera(s) join LAN via DHCP.  This  requires some special configuration steps as described in another wiki page.  The camera  is usually routed to the driver station and the connection should  be  made by name... We, therefore  configure our Axis camera with the name axis-camera4915  (as suggested [here](http://wpilib.screenstepslive.com/s/4485/m/24194/l/320463-using-the-axis-camera-at-single-network-events)).  Camera can also be configured via its web-page (access via root, password: admin or user: FRC, password: FRC).
* Additional IP devices can be assigned a static IP address.  FRC says that addresses in the range 10.TE.AM.3 to 10.TE.AM.19 are available (see [here](http://wpilib.screenstepslive.com/s/4485/m/24194/l/144985?data-resolve-url=true&data-manual-id=24194)).  These devices should communicate with roboRIO using the above name.  Also note that some special programming of the DHCP server (in the "radio"/router) are described in another wiki page.
    * linux network config:  
        * ifconfig eth0 10.49.15.3 netmask 255.255.255.0
        * route add can be used to update the routing table (but shouldn't be needed since all our traffic is local).
    * 10.49.15.10 - primary spartronics jetson
        * when running, our imgServer.py script serves images on port 5810  (see manual 4.10, rule 60)
    * 10.49.15.18 - dana's jetson
    * 10.49.15.19 - clint's jetson
