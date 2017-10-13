# Software requirements
To run this software, you will need to install Microsoft Visual C++.

# Installation
There are two main ways to run the software:
* Download and extract the software's .zip file from GitHub: https://github.com/mwarner7890/test-automation/archive/master.zip (easier)
* Clone via Git using the following command: (recommended, requires Git installation)
```
git clone https://github.com/mwarner7890/test-automation.git 
```

### Simply downloading the .zip file from GitHub will be easier, but will require downloading again every time the software has been updated. Whereas if the software is cloned via Git, a pull can be done to download new changes. A future version of the software may have a graphical interface (or a part of the main graphical interface), which can do this for the user.

# Configuring the software
When run for the first time the software will place a config JSON file in your Documents, under the name 'throughput_test'. It is required for you to enter required values for various settings, such as the FTP login details, file names and paths to download fo reach test, and so on.

# Running the software
Execute the program's executable named 'test_runner.exe', located in the 'dist' directory, via a command line.

For instance, if the software is located in C:\Users\Bob\Documents:
```
C:\Users\Bob\Documents\test-automation\dist\test_runner.exe
```

In the future, you will be able to double-click on this to launch a GUI. For the time being, however, you will have to launch the executable via the command line, providing arguments as listed below.

# Pre-conditions
* Ensure there is no internet connection on the test PC prior to running the automation software.
* Enable USB debugging on both DUTs, and ensure both devices are authorized with the test PC.
* Unlock via Swipe must be enabled (i.e. no PIN or Pattern Lock).
* Ensure that WiFi on the DUTs (if applicable), is configured to connect to a network but not enabled.
* Clear all recent screens.

# Command line arguments:
To get help/usage instructions:
```
C:\...\test_runner.exe
```
* Throughput tests
```
C:\...\test_runner.exe throughput_test 2g/3g/4g/wifi
```
An example of running multiple throughput tests (2g, 3g then WiFi):
```
C:\...\test_runner.exe throughput_test 2g 3g wifi
```
Running all throughput tests:
```
C:\...\test_runner.exe throughput_test all
```
* All standard tests:
```
C:\...\test_runner.exe standard_tests all
```
* Specific standard tests (for instance, check file commander version):
```
C:\...\test_runner.exe test_only test_file_commander_version
```

# Test Execution
* Connect device(s) to PC via USB cables.
* Ensure device(s) are in sleep mode.
* Run the test(s) desired.

# Collecting the throughput test results
* The results will be stored in two formats: CSV and XLSX.
* These will be placed in the 'throughput-test\results' directory.