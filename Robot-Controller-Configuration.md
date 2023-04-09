# Robot Controller Configuration

The controller tag specifies the type of the controller used and its port number. In this case, the controller type is "LOGITECH" and its port is "0". The id attribute can be used to give a unique identifier to the controller.

### Example

```xml

<?xml version="1.0"?>
<robot>
    <controller type="LOGITECH" port="0" id="PILOT">
        <!-- Restarts robot code -->
        <button button="RESTART" subsystemID="SwerveDrive" command="SwerveDrive_SetRelative" trigger="Pressed"></button>

        <!-- Sets new gryo offset -->
        <button button="A" subsystemID="SwerveDrive" command="SwerveDrive_UpdateFieldRelative" trigger="Pressed"></button>
        
        <!-- Open claw -->
        <button button="LEFT_SHOULDER" subsystemID="claw" command="Motor_Set" trigger="Pressed" setPower="1"></button>
        <button button="LEFT_SHOULDER" subsystemID="claw" command="Motor_Set" trigger="Released" setPower="0"></button>

        <!-- Close claw -->
        <button button="RIGHT_SHOULDER" subsystemID="claw" command="Motor_Set" trigger="Pressed" setPower="-1"></button>
        <button button="RIGHT_SHOULDER" subsystemID="claw" command="Motor_Set" trigger="Released" setPower="-.15"></button>
        
        <!-- Retract when pressed -->
        <button button="A" subsystemID="Solenoid_Subsyststem" command="Solenoid_Set" trigger="pressed" extended="false"></button>
        <button button="A" subsystemID="Solenoid_Subsyststem" command="Solenoid_Set" trigger="released" extended="true"></button>
        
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
<ul>
    <li><code>Pressed</code>: The command is executed once when the button is pressed.</li>
    <li><code>Held</code>: The command is executed continuously as long as the button is held down.</li>
    <li><code>WhenHeld</code>: The command is executed once when the button is pressed and then continues its execution until the button is released.</li>
    <li><code>Released</code>: The command is executed once when the button is released.</li>
    <li><code>Toggle</code>: Toggles the command on and off with each press of the button.</li>
</ul>
Additional parameters can be defined as attributes for the button tag, and these parameters can be consumed by the associated command.

### Parameters
<ul>
  <li><code>port</code>: The port number of the motor, sensor, or pneumatic.</li>
  <li><code>button</code>: The button on the controller being bound to a command.</li>
  <li><code>subsystemID</code>: The subsystem to which the command will call.</li>
  <li><code>command</code>: The name of the command being bound.</li>
  <li><code>setPower</code>: Set motor to a power setting between 0 and 1.</li>
  <li><code>setVelocity</code>: Set motor to a desired RPM (requires a PID).</li>
  <li><code>setPosition</code>: Set motor to a desired position (requires a PID).</li>
  <li><code>incrementPosition</code>: Increment motor position by a given constant. (requires a PID).</li>
  <li><code>stayPosition</code>: Holds motor at current position (requires a PID).</li>
</ul>
<em>*Check the Java command before using any parameter, as they are set by the command.</em>



## Default Command Configuration

### Understanding Default Commands

Default commands are defined in the robot code using XML. The code includes tags that define the subsystems and the joystick inputs, as well as the commands that are associated with these inputs.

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
<p>The <code>command</code> attribute specifies the name of the command that is executed, and this command is
    defined in the robot code. The <code>deadzone</code> attribute specifies the minimum value of the joystick input
    that is considered non-zero, while the <code>inverted</code> attribute specifies whether the input should be
    inverted or not. The <code>scale</code> attribute specifies the scaling factor for the input.</p>

### Parameters
<ul>
  <li><code>subsystemID</code>: The subsystem to which the command will call.</li>
  <li><code>axisReference</code>: The joystick on the controller being bound to a command.</li>
  <li><code>deadzone</code>: Joystick deadzone cut-off value.</li>
  <li><code>command</code>: The name of the command being bound.</li>
  <li><code>inverted</code>: Inverts output when true.</li>
</ul>
<em>*Check the Java command before using any parameter, as they are set by the command.</em>

