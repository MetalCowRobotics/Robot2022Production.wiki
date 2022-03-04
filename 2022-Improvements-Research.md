## Swerve Drive
During the 2021 offseason we wanted to try out running a swerve drive.  This was completely new to our team, and included using new motors, encoders, and programming techniques.  While previously running a classic tank drive with traction wheels we maintained pushing power but sacrificed mobility.  In 2019 we went will all Omni-wheels which gave us mobility at the cost of traction.  Looking into alternative drivetrains we decided on running swerve, which offered power, traction, and mobility.

## Falcon 500  
The Falcon 500 is a new type of motor we used this year.  Not only is it a brushless motor, but it has an integrated TalonFX motor controller built in to streamline its use.  These motors are smaller yet more powerful than any other motor and motor controller.  The Falcon 500 was produced by VEX Robotics and Cross The Road Electronics. 

## Neo 550
The Neo 550 is another new motor this year.  It is the smaller version of the REV Neo Brushless motor and replaced what we would conventionally use a bag motor for.  These motors are small, powerful, and easy to use, thanks to their compatibility with the REV Spark Max.

## Absolute Encoders
When running a Swerve drive, it is crucial that the modules know their individual rotations and keep these rotations through a power-cycle.  Typical encoders will lose their positions when not powered, so it was important to use absolute encoders, which will not.  This was our first year using these encoders

## Command-Based Programming

## Pigeon IMU/2
The Pigeon IMU is a new gyro produced by CTRE which we are using this year.  We chose this gyro for increased sensitivity, but after testing found that at fast speeds, the gyro would 'drift' and lose accuracy.  Mid-season a new release of the Pigeon came out and had much tighter tolerances.  The Pigeon 2.0 is much more reliable and includes automatic calibration.

## Pneumatics

## super string  

## CNC Router
This year we used a CNC Router to make custom prototype parts for our robot.  This increased our efficiency since we were able to design and cut out parts quickly.

## FRC Video Imaging on Raspberry Pi

## SparkMax PID Loops
Using the built-in PID loops on the SparkMax motor controllers, we were able to optimize our code, by shifting the computation off to the individual motor controllers, rather than updating several custom PID loops on the RoboRIO.

## Software Voltage Limits
This year we realized we would need to find a better way to sufficiently distribute power to all of our motors.  Running Swerve Drive consumed many of our 40 amp PDP ports, leaving few for the rest of our robot.  By limiting the power draw of our motors programmatically, we were able to place some of our motors onto 30 amp breakers without encountering any problems.