# XML Configuration for Swerve Drive Robot
This document describes an XML configuration for a Swerve Drive Robot. The configuration defines the modules, subsystems, and motors that make up the robot.
## Prerequisites
To use this configuration, you will need a robot with a Swerve Drive system. Additionally, you will need knowledge of XML markup language and the robot's hardware configuration.
## XML Configuration
The configuration is defined using XML markup language. It contains the following elements:
### Robot Element
The Robot element is the root element of the configuration. It contains an attribute called module that defines the modules used by the robot.

```xml
<robot module="1">
  <!-- Module configurations go here -->
</robot>
```
### Subsystem Element
The Subsystem element defines the subsystem used by the robot. It contains the following attributes:

* type: The type of the subsystem. In this case, it is SwerveDrive.
* id: The unique identifier for the subsystem.
* width: The width of the robot in inches.
* wheel_base: The distance between the front and rear wheels in inches.
* maxSpeedMetersPerSecond: The maximum speed of the robot in meters per second.
* maxAngularSpeed: The maximum angular speed of the robot in radians per second.
* xController: The ID of the controller for the X axis.
* yController: The ID of the controller for the Y axis.
* thetaController: The ID of the controller for the Theta axis.

```xml
<subsystem type="SwerveDrive" id="SwerveDrive" width="21" wheel_base="25.5" maxSpeedMetersPerSecond="4.8" maxAngularSpeed="6.283185307179586" xController="1" yController="1" thetaController="1">
  <!-- Module configurations go here -->
</subsystem>
```
### Module Element
The Module element defines a single swerve module. It contains the following attributes:

* id: The unique identifier for the module.
* angularOffset: The angle at which the module is mounted relative to the center of the robot.
```xml
<module id="front_left" angularOffset="-1.5707963267948966">
  <!-- Motor configurations go here -->
</module>
```
### Motor Element 
The Motor element defines a single motor used in a swerve module. It contains the following attributes:

* id: The unique identifier for the motor.
* controller: The type of motor controller. In this case, it is sparkmax.
* port: The port number on the motor controller.
* idleMode: The idle mode for the motor. In this case, it is break.

```xml
<motor id="drive" controller="sparkmax" port="4" idleMode="break">
  <!-- Encoder and PID configurations go here -->
</motor>
```
### Encoder Element

The Encoder element defines an encoder used in a motor. It contains the following attributes:

* id: The unique identifier for the encoder.
* type: The type of encoder. In this case, it is relative or absolute.
* port: The port number on the motor controller.
* distance_per_pulse: The distance traveled per encoder pulse in inches or radians.

```xml
<encoder id="driveEncoder" type="relative" port="encoder" distance_per_pulse="0.04715244973706135" />
```
### PID Element
* The PID element defines the PID controller used for a motor. It contains the following attributes:

* id: The unique identifier for the PID controller.
* encoderPort: The ID of the encoder

## SwerveDrive Example 

```xml
<subsystem type="SwerveDrive" id="SwerveDrive" width="21" wheel_base="25.5" maxSpeedMetersPerSecond="4.8" maxAngularSpeed=" 6.283185307179586" xController="1" yController="1" thetaController="1">

        <module id="front_left" angularOffset="-1.5707963267948966"> 
            <motor id="drive" controller="sparkmax" port="4" idleMode="break">
                <encoder id="driveEncoder" type="relative" port="encoder" distance_per_pulse="0.04715244973706135" />
                <pid id="PID" encoderPort="encoder" kp="0.04" ki="0" kd="0" kf="0.2081708518741928" kMinOutput="-1.0" kMaxOutput="1.0" distance_per_pulse="0.04715244973706135" />
            </motor>
            <motor id="turn" controller="sparkmax" port="3" idleMode="break">
                <encoder id="neoTurnEncoder" type="relative" port="encoder"/>
                <encoder id="turnEncoder" type="absolute" port="data" inverted="true" distance_per_pulse="6.283185307179586" />
                <pid id="PID" encoderPort="data" kp="1" ki="0" kd="0" kf="0" kMinOutput="-1.0" kMaxOutput="1.0" distance_per_pulse="6.283185307179586"
                    setPositionPIDWrappingEnabled="true" setPositionPIDWrappingMinInput="0" setPositionPIDWrappingMaxInput="6.283185307179586"/>
            </motor>
        </module>
        
        <module id="front_right" angularOffset="0">
            <motor id="drive" controller="sparkmax" port="8" idleMode="break"> 
                <encoder id="driveEncoder" type="relative" port="encoder" distance_per_pulse="0.04715244973706135" />
                <pid id="PID" encoderPort="encoder" kp="0.04" ki="0" kd="0" kf="0.2081708518741928" kMinOutput="-1.0" kMaxOutput="1.0" distance_per_pulse="0.04715244973706135" />
            </motor>
            <motor id="turn" controller="sparkmax" port="7" idleMode="break">
                <encoder id="neoTurnEncoder" type="relative" port="encoder"/>
                <encoder id="turnEncoder" type="absolute" port="data" inverted="true" distance_per_pulse="6.283185307179586" />
                <pid id="PID" encoderPort="data" kp="1" ki="0" kd="0" kf="0" kMinOutput="-1.0" kMaxOutput="1.0" distance_per_pulse="6.283185307179586"
                    setPositionPIDWrappingEnabled="true" setPositionPIDWrappingMinInput="0" setPositionPIDWrappingMaxInput="6.283185307179586"/>
            </motor>
        </module>

        <module id="back_left" angularOffset="3.141592653589793"> 
             <motor id="drive" controller="sparkmax" port="2" idleMode="break">
                <encoder id="driveEncoder" type="relative" port="encoder" distance_per_pulse="0.04715244973706135" />
                <pid id="PID" encoderPort="encoder" kp="0.04" ki="0" kd="0" kf="0.2081708518741928" kMinOutput="-1.0" kMaxOutput="1.0" distance_per_pulse="0.04715244973706135" />
            </motor>
            <motor id="turn" controller="sparkmax" port="1" idleMode="break">
                <encoder id="neoTurnEncoder" type="relative" port="encoder"/>
                <encoder id="turnEncoder" type="absolute" port="data" inverted="true" distance_per_pulse="6.283185307179586" />
                <pid id="PID" encoderPort="data" kp="1" ki="0" kd="0" kf="0" kMinOutput="-1.0" kMaxOutput="1.0" distance_per_pulse="6.283185307179586"
                    setPositionPIDWrappingEnabled="true" setPositionPIDWrappingMinInput="0" setPositionPIDWrappingMaxInput="6.283185307179586"/>
            </motor>
        </module>
        
        <module id="back_right" angularOffset="1.5707963267948966"> 
            <motor id="drive" controller="sparkmax" port="6" idleMode="break">
                <encoder id="driveEncoder" type="relative" port="encoder" distance_per_pulse="0.04715244973706135" />
                <pid id="PID" encoderPort="encoder" kp="0.04" ki="0" kd="0" kf="0.2081708518741928" kMinOutput="-1.0" kMaxOutput="1.0" distance_per_pulse="0.04715244973706135" />
            </motor>
            <motor id="turn" controller="sparkmax" port="5" idleMode="break">
                <encoder id="neoTurnEncoder" type="relative" port="encoder"/>
                <encoder id="turnEncoder" type="absolute" port="data" inverted="true" distance_per_pulse="6.283185307179586" />
                <pid id="PID" encoderPort="data" kp="1" ki="0" kd="0" kf="0" kMinOutput="-1.0" kMaxOutput="1.0" distance_per_pulse="6.283185307179586"
                    setPositionPIDWrappingEnabled="true" setPositionPIDWrappingMinInput="0" setPositionPIDWrappingMaxInput="6.283185307179586"/>
            </motor>
        </module>

        <gyro id="swerveGyro" type="ADIS16448"></gyro>

    </subsystem>
```
