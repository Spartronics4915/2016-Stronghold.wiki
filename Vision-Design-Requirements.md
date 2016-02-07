In order to have an AutoAim mode, the DriveTrain and IntakeLauncher subsystems will need to access the VisionState object. 

    VisionState.getInstance().TargetAcquired
    VisionState.getInstance().TargetX
    VisionState.getInstance().TargetY
    VisionState.getInstance().AutoAimEnabled

They will need to access the fields TargetX and TargetY, as shown above. TargetX and TargetY are the angles in degrees of the target point relative to the center of the field of view of the camera on the top of the launcher. The DriveTrain in AutoAim mode will adjust the direction that it's facing until TargetX is approximately 0. The IntakeLauncher in AutoAim mode will adjust its angle of elevation until TargetY is approximately 0. Then, either the driver will command the ball to launch or the IntakeLauncher code will command the ball to launch.

The vision subteam will be responsible for the command for entering and exiting AutoAim mode at the will of the driver. This command will be

    AutoAimControlCommand(boolean AutoAim)