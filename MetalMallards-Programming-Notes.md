Welcome to the frcInfiniteRecharge2020 wiki!

Need to add some notes here for the 2021 and beyond team.  

We use JAVA.  If you are a C++ guy/gal then feel free to follow all directions to use that language.

After the kickoff meeting of the year, you'll get a kit of parts, and instructions on how to download the WPILIB stuff from the national labs site.  

We'd recommend uninstalling VSCODE from the laptop BEFORE running this tool.  In this tool you'll have the option of installing VSCODE, make sure you do that.  It is a special version just for this.  

You'll also have to make sure you're on the right version of JAVA on the laptop.  But, we installed that after we ran the national labs tool.  

You'll also want to create a new repository in GITHUB for the project and clone it on the laptop.  We run projects from the DOCUMENTS>GITHUB directory.  When in VSCODE, create new projects in this directory as well.  Don't save in the default workspace that it wants to use.  

## ROBORIO IMAGING TOOL
Connect the RIO to the laptop using the USB cable.
Should have a shortcut to this on the desktop.  Run it as administrator. (right click on the shortcut, run as admin).
First thing to do is update the firmware.  When that is complete, click on FORMAT TARGET 

## DEPLOYING CODE TO THE RIO
In VSCODE, click in the upper right corner of the window and choose to BUILD code.  If successful, click again and choose DEPLOY code.  If build does not complete, it's debug time.  

## GENERAL LAYOUT OF CODE
All constants are defined in ROBOTMAP. 
All speed controllers and subsystems are initialized in the ROBOT file 
All joysticks/gamepads/buttons are defined and connected to commands in OI file
All commands that are called by the controls in OI are in the COMMANDS directory
All subsystems that are sent values from commands are in the SUBSYSTEMS directory

When using past projects as examples, knowing these will help you follow the code.  

## CREATE A TEST BED
It's very helpful for the programmers to create a test bed as early as possible.  When you know about how many speed controllers you'll have, etc grab and old PDP(Power distribution panel), RoboRio, PCM(pneumatic control module), VRM (voltage regular module) and speed controllers.  Connect them (with help from the team working on electronics/wiring) and connect a battery.  At first you'll use the USB cable to communicate with the RIO, but as soon as you can get an old radio setup the better.  Then you can deploy code wirelessly.  

## RADIO SETUP
NEED TO ADD INSTRUCTIONS ON HOW TO SETUP RADIO