# Motor Scripts Information & Usage

There are two python scripts that are used to control the operation of the motor. These include the _motor\_cw\.py_ and the _motor\_ccw\.py_ scripts. The usage of two scripts allowed us to more conveniently control the direction that the motor moves. Both scripts were generated from the same source, the _motor\_original.py_ script that can be found in the `scripts` directory. The fundamental difference in these scripts is the index that is used to count and fire the gpio pins that control the motor driver circuit.

Both of these files live on the raspberry pi in the `/home/yagi/motor` directory. These scripts are called directly from the _main\_control.py_ script. These scripts can also be called directly from the raspberry pi for testing/ troubleshooting purposes. The general usage of these scripts is as follows

    python3 /home/yagi/motor/motor_cw.py <steps>

    # example
    python3 /home/yagi/motor/motor_cw.py 2022

where `<steps>` is an integer representing the number of steps for the motor to move. This number is automatically calculated in the _main\_control.py_ script based on the number of antenna measurement locations desired. Keep in mind that this is based off of calibration done after setting up the apparatus. We calibrated the track by counting the number of steps needed for one full rotation. Ensure that this value remains consistent for accurate measurements.&#x20;
