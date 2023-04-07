Command Button Binding 
Overview

This page explains the command binding functionality in the WPILib library used for FRC robotics programming. Specifically, it covers how to bind commands to controller inputs using XML configuration files.
XML Configuration File

The following XML code demonstrates an example configuration file for binding commands to controller inputs:

xml

<?xml version="1.0"?>
<robot>
    <controller type="LOGITECH" port="0" id="PILOT">
        <button button="RESTART" subsystemID="SwerveDrive" command="SwerveDrive_SetRelative" trigger="Pressed"></button>
        <button button="A" subsystemID="SwerveDrive" command="SwerveDrive_UpdateFieldRelative" trigger="Pressed"></button>
        <button button="LEFT_SHOULDER" subsystemID="claw" command="Motor_Set" trigger="Pressed" setPower="1"></button>
        <button button="LEFT_SHOULDER" subsystemID="claw" command="Motor_Set" trigger="Released" setPower="0"></button>
        <button button="RIGHT_SHOULDER" subsystemID="claw" command="Motor_Set" trigger="Pressed" setPower="-1"></button>
        <button button="RIGHT_SHOULDER" subsystemID="claw" command="Motor_Set" trigger="Released" setPower="-.15"></button>
    </controller>
</robot>

Explanation

    type: The type of controller being used, in this case a Logitech controller.
    port: The port number of the controller.
    id: An optional ID for the controller, in case multiple controllers of the same type are being used.
    button: The button on the controller being bound to a command.
    subsystemID: The subsystem to which the command belongs.
    command: The name of the command being bound.
    trigger: The type of trigger for the command, such as "Pressed" or "Released".
    setPower: An optional parameter that can be defined for the command, which is up to the command to consume.

Trigger Types

The following trigger types are supported for binding commands in WPILib:

    Pressed: If the command is not currently running, it will start one time when the button is pressed.
    Held: If the command is not currently running, it will constantly run or start when the button is held down.
    WhenHeld: If the command is not currently running, it will start one time when the button is pressed and continue executing until finished or the button is no longer held down. It will not restart if the button is released and then pressed again.
    Released: If the command is not currently running, it will start one time when the button is released.
    Toggle: This trigger type is generally not recommended, as it will start the command if it is not running and stop it if it is running.

For more information on binding commands to triggers in WPILib, refer to the [official documentation](https://docs.wpilib.org/en/stable/docs/software/commandbased/binding-commands-to-triggers.html).