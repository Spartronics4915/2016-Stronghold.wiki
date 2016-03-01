Our 4 wheels are driven by 4 CANTalon-controlled motors.  These motors are connected to sensors to provide feedback for "closed-loop" modes of operation.  Our drivetrain employs [quadrature-encoders](https://en.wikipedia.org/wiki/Rotary_encoder) to keep the TalonSRX aware of what the motor has actually accomplished.  Two of the four CANTalons are configured in follow mode, so we need only operate on two of the four (one leader, one follower per side).  Device identifiers and initialization can be found in RobotMap.java.

Binnur and Riyadth propose that we generally operate in Speed mode (which is one of a few "closed-loop" modes). Speed mode offers us the advantage of using complex control to gently navigate the bumpy barriers during autonomous mode.  It's proposed that we settle on speed mode for both autonomous and teleop unless real driving experience suggests that percernt-vbus mode is preferrable.  Clio provided feedback that speed-mode seemed fine given here few minutes evaluating this question.  Speed mode requires that we think more clearly about measurements for speed and distance and this overlaps with requirements for interfaces for teleop (think throttle) and autonomous (with and without vision).

The executive summary:
* we can employ DriveTrain:setMaxOutput to select a maximum speed.  Units are obscure:  encoder ticks per 100ms.
We need to be very careful to ensure that sampling the joystick throttle only happen in teleop mode.
* all calls to arcadeDrive should be on [-1, 1] signifying maximum backward-to-forward velocity.  Note that these values presume that setMaxOutput has already been called to establish the legal range of outputs.
* we need to establish reasonable values to pass to setMaxOutput for teleop and for autonomous. Docs/code state:
   * speed is measured in position ticks / 100ms. 
   * in speed mode, outputValue is in position change / 10ms.

**4915::DriveTrain** object implements lite cover functions atop WPI::RobotDrive:
* constructed with only two motors (therefore follower mode is implied)
* arcadeDrive(stick)  ==> robotDrive.arcadeDrive(stick)
* driveStraight(double speed) ==> robotDrive.arcadeDrive(speed, 0)
* turn(boolean left) ==> robotDrive.arcadeDrive(0, -.7);
* stop()  ==> robotDrive.stopMotor();

**WPI::RobotDrive** implements synchronization of 2 or 4 motors (2 in our case)
* arcadeDrive(stick): calls stick.getX & getY presumably on [-1, 1]
* arcadeDrive(double moveValue, double rotateValue, boolean squaredInputs=true)
  * Assumes move and rotate are on [-1, 1]
  * Does a little math to map move and rotate in left and right, squares result
  * Invokes setLeftRightMotorOutputs
     * Presumes are on [-1., 1.]
     * Applies m_maxOutput (which has no apparent limit and whose range/interpretation depends on the control mode).
     * Invokes 'set' method on the actual drives: ie: CANTalon::set
     * stopMotor:  calls CANTalon::set(0)

**WPI::CANTalon** implements communication to Talon motor controls
* Constructed in 4915::RobotMap.java with deviceNumber
    * m_controlEnabled = true
    * m_feedbackDevice = QuadEncoder
    * m_controlMode = PercentVbus
    * m_codesPerRef = 0 (set via configEncoderCodesPerRev)
* changeControlMode (default mode is Percent Vbus aka: open-loop)
    * Effect doesn't kick in 'til ensuing "set" call
* set: CanTalonJNI.SetDemand(ScaleVelocityToNativeUnits(outputValue)); //can invert too
* ScaleVelocityToNativeUnits(rpm)
    * Rpm: double precision value representing number of rotations per minute of selected feedback sensor.
      If user has never called the config routine for the selected sensor, then the caller is likely passing 
      rotations in engineering units already, in which case it is returned as is.
    * GetNativeUnitsPerRotationScalar depends on how the CANTalon was configured… By default, QuadEncoders is 
      assumed and we don't currently call configEncoderCodesPerRev, so: speed is measured in "engineering units" 
      per minute.

Want more? 
* [RobotPy Docs](http://robotpy.readthedocs.org/en/latest/wpilib/CANTalon.html)
* [Mediocre WPI Docs](http://first.wpi.edu/FRC/roborio/release/docs/java/edu/wpi/first/wpilibj/CANTalon.html)
* Read the source code via
    git clone https://usfirst.collab.net/gerrit/allwpilib