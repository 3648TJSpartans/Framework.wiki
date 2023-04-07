# Command Button Binding 
## Overview

This page explains the command binding functionality in the WPILib library used for FRC robotics programming. Specifically, it covers how to bind commands to controller inputs using XML configuration files.
XML Configuration File

The following XML code demonstrates an example configuration file for binding commands to controller inputs:

```xml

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
```

### Keywords
<ul>
  <li>type: The type of controller being used, in this case a Logitech controller.</li>
  <li>port: The port number of the controller.</li>
  <li>id: An optional ID for the controller, in case multiple controllers of the same type are being used.</li>
  <li>button: The button on the controller being bound to a command.</li>
  <li>subsystemID: The subsystem to which the command belongs.</li>
  <li>command: The name of the command being bound.</li>
  <li>trigger: The type of trigger for the command, such as "Pressed" or "Released".</li>
  <li>setPower: An optional parameter that can be defined for the command, which is up to the command to consume.</li>
</ul>

