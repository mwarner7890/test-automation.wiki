# Software requirements
To run this software, you will need to install Microsoft Visual C++.

# Installation
There are two main ways to run the software:
* Download and extract the software's .zip file from GitHub: https://github.com/mwarner7890/test-automation/archive/master.zip (easier)
* Clone via Git using the following command: (recommended, requires Git installation)
    git clone https://github.com/mwarner7890/test-automation.git 

## Simply downloading the .zip file from GitHub will be easier, but will require downloading again every time the software has been updated. Whereas if the software is cloned via Git, a pull can be done to download new changes. A future version of the software may have a graphical interface (or a part of the main graphical interface), which can do this for the user.

# Running the software
Execute the program's executable named 'test_runner.exe', located in the 'dist' directory, via a command line.

For instance, if the software is located in C:\Users\Bob\Documents:
    C:\Users\Bob\Documents\test-automation\dist\test_runner.exe

In the future, you will be able to double-click on this to launch a GUI. For the time being, however, you will have to launch the executable via the command line, providing arguments as listed below.

# Pre-conditions

* Ensure there is no internet connection on the test PC prior to running the automation software
* Enable USB debugging on both DUTs, and ensure both devices are authorized with the test PC
* Unlock via Swipe must be enabled (i.e. no PIN or Pattern Lock)
* Ensure that WiFi on the DUTs (if applicable), is configured to connect to a network but not enabled
* Clear all recent screens

# Test Execution

* Connect devices to PC via USB cables.
* Ensure phones are in Sleep mode.

* Command line arguments:

* "test_runner.exe" to get help/usage instructions.
* "test_runner.exe throughput_test 4g" to run the 4G throughput case (and so on)

