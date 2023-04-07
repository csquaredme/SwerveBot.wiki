# Data/Variables Needed
## Robot Odometery
* SwerveModule.java:23 kAngleEncoderResolution // 7 PPR for PG
* SwerveModule.java:24 kDriveEncoderResolution // ???

## Robot Kinematics: Wheel size and positions relative to center of robot in Meters
Measure in meters the width (W) distance length (L) between the wheels 
* SwerveModule.java:22 kWheelRadius  // in Meters
* DriveTrain.java:20  m_frontLeftLocation = new Translation2d(0.381, 0.381);
* DriveTrain.java:21  m_frontRightLocation = new Translation2d(0.381, -0.381);
* DriveTrain.java:22  m_backLeftLocation = new Translation2d(-0.381, 0.381);
* DriveTrain.java:23  m_backRightLocation = new Translation2d(-0.381, -0.381);

# Settings
* DriveTrain.java:17  kMaxSpeed = 3.0; // 3 meters per second
* DriveTrain.java:18 kMaxAngularSpeed = Math.PI //1/2 rotations per second

## PID and other tuning parameters
* SwerveModule.java:37   m_drivePIDController Kp, Ki, Kd
* SwerveModule.java:40    m_turningPIDController Kp, Ki, Kd
* SwerveModule.java:49 m_driveFeedforward ks, kv
* SwerveModule.java:50 m_turnFeedforward ks, kv



# Purchased Swerve Drive Parts

Wiki for the Swerve Drive: https://github.com/FrcTeam4919/Robot2021/wiki/Swerve-Drive
* https://www.andymark.com/products/swerve-and-steer?Assembled%20or%20Kit=Kit&quantity=1&Drive%20Motor=CIM&Rotation%20Encoder=PG%20Encoder&Steer%20Motor=PG
* PG Encoder: https://www.andymark.com/products/hall-effect-two-channel-encoder
* Motors are NEO?

# Papers
https://www.chiefdelphi.com/t/paper-4-wheel-independent-drive-independent-steering-swerve/107383


# Posts
https://www.chiefdelphi.com/t/andymark-swerve-steer-modules/396145

# Controls

See wiki for the CAN Mapping: https://github.com/FrcTeam4919/Frankenbot2022/wiki

DriveTrain.java 25-30
* driveMotorChannel CAN output for the drive motor. SPARKMAX
* turningMotorChannel CAN output for the turning motor. VICTOR SPX
* driveEncoderChannelA DIO input for the drive encoder channel A
* driveEncoderChannelB DIO input for the drive encoder channel B
* turningEncoderChannelA DIO input for the turning encoder channel A
* turningEncoderChannelB DIO input for the turning encoder channel B
* ADIS16448_IMU m_imu



