1. Clone the git repository: https://github.com/diydrones/ardupilot/
2. Export the bin folder similar to: `export PATH=$PATH:$HOME/ardupilot/Tools/autotest`
   It is recommended to add this to your `~/.bashrc` file.
3. cd into `ardupilot/ArduCopter` and run:

     ~~~~~
     sim_vehicle.sh -w
     ~~~~~
   
    This will take a long time. When it says `GPS lock...`, press `CTRL+C`
4. Run the simulator:

    ~~~~~
    ./ArduCopter.elf --home -31.98,115.818,10,0 --model quad
    ~~~~~

5. Run `picopter`. It should connect on TCP `127.0.0.1:5760`
   From picopterx/code/
   ~~~~~
   bin/picopter
   ~~~~~

6. You can connect MAVProxy to e.g. `tcp:127.0.0.1:5762` and MissionPlanner to `tcp:127.0.0.1:5763`
    ~~~~~
    mavproxy.py --master=tcp:localhost:5762
    ~~~~~

7. Take Off Using mavproxy.  You need to disable the arming checks, arm the copter, throttle up and set a mode.
     ~~~~~
     param set arming_check 0
     arm throttle
     rc 3 1800
     mode guided
     ~~~~~

8. Alternatively, you can now take off by:
     1. Disabling arming checks (as before)
     2. Arming the throttle (can be done either in Mission Planner/APM planner/MAVProxy)
     3. Sending the takeoff command from our GCS (dropdown menu from 'Begin Flight' button).

If you want to test serial instead, you can use `socat` to emulate one:

~~~~~~
sudo socat  pty,link=/dev/ttyAMA0,raw,b115200  tcp:localhost:5760
sudo chmod 777 /dev/ttyAMA0
~~~~~~
