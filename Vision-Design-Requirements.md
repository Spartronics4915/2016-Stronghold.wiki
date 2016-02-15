In order to have an AutoAim mode, the DriveTrain and IntakeLauncher subsystems will need to access the VisionState object.
   
    //If not foo, act normally. If foo, we will invoke methods on the driveTrain and/or the IntakeLauncher
    boolean foo = VisionState.getInstance().followTargetX(Robot.driveTrain)
    boolean foo2 = VisionState.getInstance().followTargetY(Robot.IntakeLauncher)

We did this because we are creating new states in the VisionState Object (scanning mode vs targeting mode)

    //Not this way (we reworked this to privatize these fields)
    VisionState.getInstance().TargetsAcquired
    VisionState.getInstance().TargetX
    VisionState.getInstance().TargetY
    VisionState.getInstance().AutoAimEnabled
    //Do not use these four lines of code

They will need to access the fields TargetX and TargetY, as shown above (first way not second way). TargetX and TargetY are the angles in degrees of the target point relative to the center of the field of view of the camera on the top of the launcher. The DriveTrain in AutoAim mode will adjust the direction that it's facing until TargetX is approximately 0. The IntakeLauncher in AutoAim mode will adjust its angle of elevation until TargetY is approximately 0. Then, either the driver will command the ball to launch or the IntakeLauncher code will command the ball to launch.

The vision subteam will be responsible for the command for entering and exiting AutoAim mode at the will of the driver. This command will be

    AutoAimControlCommand(boolean AutoAim, VisionState::TargetIdentifier)

TargetIdentifier tells us whether the driver wants to shoot at the high goal or the low goal


During Competitions

We have 2 modes (Auto and Teleop). In Auto, the robot knows when it has crossed the outer works. After this, we should enter AutoAim mode and shoot. Knowing the initial position of the robot on the field is key to determining in which direction we should look for a target. Therefore we need to have a method in Auto to characterize initial position. The driver also wants a way to target the high goal OR the low goal, in both Auto and Teleop.

In Teleop, when the driver enters AutoAim mode, we would like to have absolute position and direction values so that we can eliminate some vision targets.



ToDo

On/off for the green LED ring and white spotlight(which we need to get). (software, relay(pwm))

We need to get rid of some blobs using absolute elevation/position (from the gyro) and using history

We need to check that AutoAim can control the launcher - dance2 mode

We need a mounting device for the Jetson

We need to deal with rebooting (automatically enter simpleblob mode

We need scan capability (if we are in AutoAim mode and TargetsAcquired = false)