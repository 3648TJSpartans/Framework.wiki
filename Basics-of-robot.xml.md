# Basics of robot.xml
## Introduction 
The robot.xml is an XML document that describes the configuration of a robot's subsystems. The document contains information about the type of subsystems, the motors, encoders, and PID controllers associated with them. The document is written in XML format and follows a specific syntax.

## Syntax
The root element of this XML document is "robot". Within the "robot" element, there are several "subsystem" elements. Each "subsystem" element has a "type" attribute and an "id" attribute. The "type" attribute specifies the type of subsystem, while the "id" attribute provides a unique identifier for the subsystem.
```xml
<?xml version="1.0"?>
<robot>
<subsystem type="Subsystem Type" id="SubsystemID">

</subsystem>

</robot>
```
Each subsystem element has a type attribute that specifies the type of subsystem it is, and an id attribute that uniquely identifies the subsystem. Within each subsystem element, there is a motor or motor group element, which represents the motor(s) that make up the subsystem.

The motor element should have the following attributes:

* id: A unique identifier for the motor.
* controller: The type of motor controller being used (in this case, sparkmax).
* port: The port number on the motor controller to which the motor is connected.
* inverted (optional): A boolean value that specifies whether the motor output is inverted or not.
* idleMode (optional): The idle mode of the motor, which can be set to break or coast.

```xml
 <subsystem type="Motor" id="armChain">
        <motor id="armChain_Motor" controller="sparkmax" port="11" idleMode="break">

        </motor>
    </subsystem>
```
The motor element can also contain one or more encoder elements and a pid element.
encoder element defines an encoder connected to the motor. It can have the following attributes:

* id: A unique identifier for the encoder.
* port: The port number on the motor controller to which the encoder is connected.
* type (optional): The type of encoder being used, which can be set to relative or absolute.
* inverted (optional): A boolean value that specifies whether the encoder output is inverted or not.
* vendor (optional): The vendor or manufacturer of the encoder.
* port_one (optional): The first port number of the encoder if there are multiple ports.

```xml
<subsystem type="Motor" id="armChain">
        <motor id="armChain1" controller="sparkmax" port="11" idleMode="break">
            <encoder id="armChainEncoder" port="encoder" />
        </motor>
    </subsystem>
```