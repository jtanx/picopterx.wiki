1. Clone the git repository: https://github.com/diydrones/ardupilot/
2. Export the bin folder similar to: `export PATH=$PATH:$HOME/ardupilot/Tools/autotest`
   It is recommended to add this to your `~/.bashrc` file.
3. cd into `ardupilot/ArduCopter`. To ensure that the simulator matches the physical platform, checkout the version of source code used on the Pixhawk - at the time of writing, this is 3.3.
    
     ~~~~~
     git checkout 340970fc95a04da31895243efaf08436c75ded0e
     git checkout -b ArduCopter-3.3
     ~~~~~
4. Run:

     ~~~~~
     sim_vehicle.sh -w
     ~~~~~
   
    This will take a long time. When it says `GPS lock...` (or when it errors because numpy is missing), press `CTRL+C`
5. Run the simulator:

    ~~~~~
    ./ArduCopter.elf --home -31.98,115.818,10,0 --model quad
    ~~~~~

   I recommend running this command in a dedicated folder - over time it builds up data logs which take up space. Having it in a dedicated folder makes it easy to delete them once in a while. I also recommend adding this command as an alias in your bashrc file. E.g:

     ~~~~~
     alias ardusim="/home/pi/software/ardupilot/ArduCopter/ArduCopter.elf --home -31.98,115.818,10,0 --model quad"
     ~~~~~

    Then when you restart your terminal (or re-source `bashrc`) you can just type `ardusim` to start it.

6. Run `picopter`. It should connect on TCP `127.0.0.1:5760`
   From picopterx/code/
   ~~~~~
   bin/picopter
   ~~~~~

7. You can connect MAVProxy to e.g. `tcp:127.0.0.1:5762` and MissionPlanner to `tcp:127.0.0.1:5763`
    ~~~~~
    mavproxy.py --master=tcp:localhost:5762
    ~~~~~

8. Take Off Using mavproxy.  You need to disable the arming checks, arm the copter, throttle up and set a mode.
     ~~~~~
     param set arming_check 0
     arm throttle
     rc 3 1800
     mode guided
     ~~~~~

     **NOTE**: As of 12/10/2015 (AC-3.3), there appears to be a bug in SITL (or perhaps that and that I'm running it in a VM). When you arm the throttle for the first time it may suddenly disarm with an "EKF Variance" error, dropping it into Land mode. This appears to not be an issue with our code, because I can reproduce this without running our code at all. It usually works fine after this if you just switch the mode back to Guided and re-arm.
9. Alternatively, you can now take off by:
     1. Disabling arming checks (as before, or you can edit this parameter in the 'Full parameter list' option in Mission Planner)
     2. Arming the throttle (can be done either in Mission Planner/APM planner/MAVProxy) and switching to GUIDED mode (auto mode)
     3. Sending the takeoff command from our GCS (dropdown menu from 'Begin Flight' button).

If you want to test serial instead, you can use `socat` to emulate one:

~~~~~~
sudo socat  pty,link=/dev/ttyAMA0,raw,b115200  tcp:localhost:5760
sudo chmod 777 /dev/ttyAMA0
~~~~~~
