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
</ul>




## Default Command Configuration

### Understanding Default Commands

Default commands are defined in the robot code using XML or other programming languages. The code typically includes tags that define the subsystems and the joystick or controller inputs, as well as the commands that are associated with these inputs.

For example, consider the following default commands:

```xml

<defaultCommand subsystemID="armChain" axisReference="LEFT_JOYSTICK_X" command="Motor_Default" deadzone=".2" inverted="true" scale=".7"></defaultCommand>
<defaultCommand subsystemID="arm" axisReference="LEFT_JOYSTICK_Y" command="Motor_Default" deadzone=".2" inverted="true" scale=".7"></defaultCommand>
<defaultCommand subsystemID="wrist" axisReference="RIGHT_JOYSTICK_Y" command="Motor_Default" deadzone=".2"></defaultCommand>
```
<p>In this code, the first two default commands are associated with the left joystick of the controller, while the third
    command is associated with the right joystick. The <code>subsystemID</code> attribute specifies the subsystem that
    the command is associated with, while the <code>axisReference</code> attribute specifies the axis of the joystick
    that the command is associated with.</p>
<p>The <code>command</code> attribute specifies the name of the command that is executed, and this command is usually
    defined in the robot code. The <code>deadzone</code> attribute specifies the minimum value of the joystick input
    that is considered non-zero, while the <code>inverted</code> attribute specifies whether the input should be
    inverted or not. The <code>scale</code> attribute specifies the scaling factor for the input, and is used to adjust
    the speed of the subsystem movement.</p>

### Customizing Default Commands

<p>Default commands can be customized according to the specific requirements of the robot and its subsystems. The
    deadzone and scale attributes can be adjusted to ensure that the subsystem movement is smooth and accurate, while
    the inverted attribute can be used to reverse the direction of movement if needed.</p>
<p>Custom commands can also be created to replace the default commands, and these commands can be defined in the robot
    code using XML or other programming languages. These custom commands can be associated with the joystick or
    controller inputs, and can be used to control the movement and functionality of the robot in a more specific and
    precise manner.</p>
