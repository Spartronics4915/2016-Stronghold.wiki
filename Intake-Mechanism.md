The intake mechanism consists of two flywheels, a pneumatic, and the aimer. We access the the flywheels through CANTalon speed controllers. These are not using any advanced sensors. The flywheels will first spin inwards to bring the ball into the aimer. Then once the aimer has been aimed, the flywheels will spin outwards in order to launch the ball. The aimer is also controlled with a CANTalon. However, this motor is using a potentiometer and two limit switches. Lastly there is a pneumatic piston that shoves the ball into the flywheels when launching is desirable. 

Commands: 
     
     ActivateLauncherServoCommand:
          Moves the launcher servos to push the ball into the launch flywheels. (test only)

     RetractLauncherServoCommand: 
          Moves the launcher servos back to their neutral position. (test only)

     AimWithLauncherCommand:
          The default command, allows the set point to be continuously manipulated by the joystick or by vision.

     LauncherGoToAngleCommand:
          A command that takes a value in degrees and moves the launcher to that angle.

     LauncherGoToNeutralPositionCommand:
          Sets the launcher to whatever is defined as the neutral position, which at the moment is (20) degrees.

     IntakeBallCommand:
          This is the command to grab the ball, it spins the wheels inward, and stops spinning them after (10) seconds or 
          when the limit switch in the back of the basket is pressed. When it stops the launcher moves to a neutral
          position.

     LaunchBallCommandGroup:
          Triggers a series of commands that will launch the ball. The individual commands that are a part of this group 
          should not be used except for testing. This group starts by using SpinLaunchWheelsOutCommand to make the wheels 
          ready to launch the ball. Then there is a (.5) second wait to ensure the wheels get up to speed. Next there is 
          the ActivateLaunchServosCommand, which moves the servos so that they push the ball into the flywheels. Then 
          there is a (1) second wait to ensure the ball has time to get launched. Finally, the servos move back to 
          neutral position and the wheels stop, ending the command group.  


     StopWheelsCommand:
          Stops the wheels in case they are moving and we want them to stop


If a command is in the code but isn't mentioned here then either we aren't using it or I forgot to add it.