Welcome to the Framework wiki!

# Getting Started
Welcome to the Team 3648 Java FRC Framework wiki! This page will provide you with all the information you need to get started using the framework.

Why Should I Use the Framework?

The Team 3648 Java FRC Framework is designed to simplify the programming process for FIRST Robotics Competition (FRC) teams. It allows teams to easily program their robot using XML files to store hardware constants and a command-based system for autonomous program writing. The framework also includes generic commands like Motor_Set or Motor_Default, as well as specialized subsystem commands that can be added. By using this framework, teams can focus on building their robot rather than spending time on programming.

How to Use the Framework

Before you begin using the framework, there are a few prerequisites that you need to have installed on your system:

    WPILib
    Java Development Kit (JDK) version 11 or higher.
    FRC RoboRio and a compatible hardware.

Once you have these prerequisites installed, you can follow these steps to start using the framework:

    Clone or download the repository.
    Open the project in your preferred Java IDE.
    Build the project using Maven.
    Define your robot hardware constants in src/main/java/frc/robot/Robot.java file.
    Create your autonomous programs in the src/main/deploy/auton folder.
    Define your control mappings in the src/main/deploy/controller folder.
    Deploy the code to your robot and run it.
    Monitor the robot through Shuffleboard and terminal.

- [Declaring constants](https://github.com/3648TJSpartans/Framework/wiki/Basics-of-robot.xml)

- [How to control the robot](https://github.com/3648TJSpartans/Framework/wiki/Basics-of-robot.xml)

- [Setting up autonomous](https://github.com/3648TJSpartans/Framework/wiki/Basics-of-robot.xml)