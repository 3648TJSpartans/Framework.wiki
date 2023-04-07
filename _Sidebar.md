# Robot Controller Configuration

The controller tag specifies the type of the controller used and its port number. In this case, the controller type is "LOGITECH" and its port is "0". The id attribute can be used to give a unique identifier to the controller.

### Example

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

## Button Configuration

The button tag is used to define a button on the controller and its corresponding actions. The button attribute specifies the name of the button, and the subsystemID attribute specifies the subsystem that the button is associated with. The command attribute specifies the command that is executed when the button is pressed, and the trigger attribute specifies the type of trigger that is used for the command.

The trigger attribute can have different values depending on the desired behavior of the command:

    Pressed: The command is executed once when the button is pressed.
    Held: The command is executed continuously as long as the button is held down.
    WhenHeld: The command is executed once when the button is pressed and then continues its execution until the button is released.
    Released: The command is executed once when the button is released.
    Toggle: Toggles the command on and off with each press of the button.

Additional parameters can be defined as attributes for the button tag, and these parameters can be consumed by the associated command.
### Keywords
<ul>
  <li>type: The type of controller being used, in this case a Logitech controller.</li>
  <li>port: The port number of the controller.</li>
  <li>id: An optional ID for the controller, in case multiple controllers of the same type are being used.</li>
  <li>button: The button on the controller being bound to a command.</li>
  <li>subsystemID: The subsystem to which the command belongs.</li>
  <li>command: The name of the command being bound.</li>
  <li>trigger: The type of trigger for the command, such as "Pressed" or "Released".</li>
</ul>




## Default Command Configuration

The defaultCommand tag is used to specify the default command for a subsystem. The subsystemID attribute specifies the ID of the subsystem, and the axisReference attribute specifies the axis of the controller that the command is associated with.

The inverted attribute specifies whether the input should be inverted or not, and the deadzone attribute specifies the minimum value of the input that should be considered non-zero.
