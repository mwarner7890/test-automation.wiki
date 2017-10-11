# Software requirements

To run this software, you will need to install:

* Microsoft Visual C++
* Android Studio (installs adb, which is needed by the software)

# Installation

There are two main ways to run the software:
* Download and extract the software's .zip file from GitHub: https://github.com/mwarner7890/test-automation/archive/master.zip (easier)
* Clone via Git: git clone https://github.com/mwarner7890/test-automation.git (recommended)

# Running the software

Execute the program's executable named 'test_runner.exe', located in the 'dist\test_runner' directory.

In the future, you will be able to double-click on this to launch a GUI. For the time being, however, you will have to launch the executable via the command line, providing arguments as listed below.

# Pre-conditions

* Ensure there is no internet connection on the PC prior to running the automation software
* Enable USB debugging on both devices under tests
* Unlock via Swipe must be enabled (i.e. no PIN or Pattern Lock)
* Ensure that WiFi on the DUTs (if applicable), is configured to connect to a network but not enabled
* For Cellular Testing, ensure correct RAT is manually selected
* Clear all recent screens

# Test Execution

* Connect devices to PC via USB cables.
* Ensure phones are in Sleep mode.

* Open command prompt.

* Navigate to the 'dist\test_runner' directory in the software's files.
* Type "test_runner.exe" to get help/usage instructions.
* Type "test_runner.exe throughput_test 4g" to run the 4G throughput case (and so on)

