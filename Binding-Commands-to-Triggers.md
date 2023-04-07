# Binding Commands to Triggers

The following XML code contains examples of binding commands to triggers in a FRC (FIRST Robotics Competition) robot using WPILib and the Command-Based architecture.

```xml

<?xml version="1.0"?>
<robot>
    <controller type="LOGITECH" port="0" id="PILOT">
        <!-- Pressed: if not running, starts 1 time when pressed -->
        <button button="RESTART" subsystemID="SwerveDrive" command="SwerveDrive_SetRelative" trigger="Pressed"></button>
        
        <!-- WhenHeld: if not running, starts it 1 time and continues it execution until finished or not held. Does not restart -->
        <button button="A" subsystemID="SwerveDrive" command="SwerveDrive_UpdateFieldRelative" trigger="Pressed"></button>
        
        <!-- Held: if not running, constantly runs or starts it while held -->
        <button button="LEFT_SHOULDER" subsystemID="claw" command="Motor_Set" trigger="Pressed" setPower="1"></button>
        <button button="LEFT_SHOULDER" subsystemID="claw" command="Motor_Set" trigger="Released" setPower="0"></button>
        <button button="RIGHT_SHOULDER" subsystemID="claw" command="Motor_Set" trigger="Pressed" setPower="-1"></button>
        <button button="RIGHT_SHOULDER" subsystemID="claw" command="Motor_Set" trigger="Released" setPower="-.15"></button>
        
        <!-- Toggle: generally not recommended. If stopped, starts. If started, stops. -->
        <!-- <button button="A" subsystemID="Solenoid_Subsyststem" command="Solenoid_Set" trigger="pressed" extended="false"></button>
        <button button="A" subsystemID="Solenoid_Subsyststem" command="Solenoid_Set" trigger="released" extended="true"></button> -->
        
        <!-- Additional parameters can be defined. It's up to the command to consume these. -->
        <defaultCommand subsystemID="SwerveDrive"
            axis_sideway="LEFT_JOYSTICK_Y" scale_sideway="1"
            axis_forward="LEFT_JOYSTICK_X" scale_forward="1"
            axis_turn="RIGHT_JOYSTICK_X" scale_turn="1"
            command="SwerveDrive_Default"
            deadzone="0.1"
        />
    </controller>
</robot>
```

In this example, the XML code defines various buttons on a LOGITECH controller and their corresponding subsystems and commands, as well as default commands for the SwerveDrive subsystem. The trigger attribute specifies when the command should be executed based on the button press.

Note that the different trigger types have different behaviors when the command is already running (i.e. whether the command is restarted or not). The button element with the Toggle trigger type is commented out as it is generally not recommended to use.

Additionally, the defaultCommand element sets default commands for the subsystems, which can be overridden by specific button bindings. The setPower attribute in the button elements specifies additional parameters that can be consumed by the command.

For more information on binding commands to triggers in WPILib, refer to the [official documentation](https://docs.wpilib.org/en/stable/docs/software/commandbased/binding-commands-to-triggers.html).