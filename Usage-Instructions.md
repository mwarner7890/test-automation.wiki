# Notes
In the future, the tool will automatically run through all Cellular RATs and WiFi.
A dedicated Windows automation PC is currently used.
Once proven locally, the solution will be made portable and instructions provided to run on a local PC.  The solution will be delivered compiled so Python, etc is not needed.


# Pre-conditions

* Enable USB debugging on both devices under tests
* Unlock via Swipe must be enabled (i.e. no PIN or Pattern Lock).
* Ensure that WiFi (if applicable), is configured to connect to a network but not enabled.
* For Cellular Testing, ensure correct RAT is manually selected.
* Clear all recent screens.

# Test Execution

* Connect devices to PC via USB cables.
* Ensure phones are in Sleep mode.

* Open command prompt.
(Currently the tool can only be accessed via the command line interface.  However, a basic GUI may be developed in the future as needed.)

* Navigate to the relevant path
* Type "python test_runner.py" to get help/usage instructions.
* Type "python test_runner.py throughput_test 4g" to run the 4G throughput case (and so on)

