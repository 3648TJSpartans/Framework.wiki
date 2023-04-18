# Coding Autonomous code
## Introduction
The auton folder is used to create several auton paths during the autonomous period of the game. First, create an XML file in the auton folder and name it with a name that resembles what the code will do.  

## Syntax 
The <robot> element is the root element of the code and contains the entire program. It has no attributes and is used to group all the code together. This is the root element of the document. It contains all other elements.

The element contains the autonomous code for the robot. It has two attributes:

* id: A unique identifier for the autonomous routine.
* nextstep: The first step to execute in the autonomous routine.

```xml 
<?xml version="1.0"?>

<robot>
    <auton id="score_balance" nextstep="start">

    </auton>
</robot>
```

### SequentialCommandGroup
The SequentialCommandGroup element contains a sequence of commands that the robot will execute in order. It has two attributes:

* id: A unique identifier for the command group.
* firststep: The first step to execute in the command group.

```xml
<?xml version="1.0"?>

<robot>
    <auton id="score_balance" nextstep="start">
      <SequentialCommandGroup id="start" firststep="intakestart">

      </SequentialCommandGroup>
    </auton>
</robot>
```
### parallelCommandGroup
The parallelCommandGroup element is similar to SequentialCommandGroup, but it runs multiple commands simultaneously instead of in sequence. It has two attributes:

* id: A unique identifier for the command group.
* firststep: The first step to execute in the command group.

```xml
<robot>
    <auton id="score_balance" nextstep="start">
        <parallelCommandGroup id="drive-transport" firststep="backup" nextstep="balance">

        </parallelCommandGroup>
    </auton>
</robot>

```
### Command 

The command element represents a single command that the robot will execute. It has several attributes:
* button: The button on the controller being bound to a command.
* subsystemID: The subsystem to which the command will call.
* command: The name of the command being bound.
* setPower: Set motor to a power setting between 0 and 1.
* setVelocity: Set motor to a desired RPM (requires a PID).
* setPosition: Set motor to a desired position (requires a PID).
* incrementPosition: Increment motor position by a given constant. (requires a PID).


```xml
<robot>
    <auton id="score_balance" nextstep="start">
      <SequentialCommandGroup id="start" firststep="stayClaw">
            <command type="Motor_Set" subsystemID="claw" setPower="-.5" id="stayClaw" nextstep="delay1"/>
            <command type="Util_Delay" delayLength="2" id="delay1" nextstep="clawOpen"/>
            <command type="Motor_Set" subsystemID="claw" setPosition="1" id="clawOpen" nextstep="clawNext"/>
            <command type="Motor_Set" subsystemID="claw" incrementPosition="1" id="clawNext" nextstep="thing"/>
      </SequentialCommandGroup>
    </auton>
</robot>
```
The commands types include: 

* Motor_Set: Sets the power or position of a motor.
* Util_Delay: Pauses the program for a specified amount of time.
* SwerveDrive_Set: Sets the movement and direction of the robot's swerve drive system.
* scorePos: Moves the robot to a specified position for scoring.
* SwerveDrive_Balance: Attempts to balance the robot on a platform.
* TankDrive_Set: Sets the movement and direction of the robot's tank drive system.