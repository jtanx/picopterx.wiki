This page lists a few pointers for working with the Pixhawk (ArduCopter) and MAVLink. 

From a top-down perspective:

1. Establish a connection that MAVLink can use. Commonly this is a serial connection. However, MAVLink is also supported over TCP and UDP connections. TCP connections are used when connecting to the SITL simulator. UDP connections may also be used on a physical platform e.g. communicating between control systems. But not to the Pixhawk. This must be through a serial connection. TCP is not recommended for use outside of the simulator due to various reasons...
2. Establish an input message processing loop. Essentially, you should have one place where all messages are received and processed from the MAVLink stream. If more than one component needs access to that data, find some way to distribute it. On our system, this is done using threading and locks (mutexes). The basic way that this works is:

      ~~~~~
      <Establish communications link>
      <Start input thread>

      Input thread:
      while !shutdown:
           if <non-blocking-read> and have message as <mavlink_msg_t msg>:
                  switch(msg.msgid) {
                       case MAVLINK_MSG_ID_XXX:
                           mavlink_XXX_t xxx;
                           mavlink_msg_xxx_decode(&msg, &xxx);
                           <Do something with xxx>
                  }
      ~~~~~

      All messages follow this same pattern. Note the MAVLink C header has more than one function to decode and encode messages. One example is shown above.
3. Send messages to the Pixhawk via the MAVLink protocol to make it do things. Luckily for us, TCP and serial communications is thread-safe (or it should be), so you don't really have to worry about only having one thread sending data at any one time. Example:

     ~~~~~
     mavlink_msg_t msg;
     mavlink_XXX_t xxx;
     xxx.target_system = <System ID, get this from the heartbeat message>;
     xxx.target_component = <Component ID of the Pixhawk, again get from heartbeat>;
     <Fill in the rest of xxx>
     mavlink_msg_XXX_encode(<System ID>, <ID for our controller; make one up>, &msg, &xxx);
     <Send message>
     ~~~~~

But what messages do you send? What messages are there? The common message set is [here](http://mavlink.org/messages/common), while the message set specific to the APM platform is [here](http://mavlink.org/messages/ardupilotmega). ***However***, beware of some pitfalls:

1. The MAVLink specification is just that - a specification. ArduCopter ***does not*** necessarily follow it!
2. Not all messages are implemented by Arducopter!
3. Not everything is explained about the mechanics of the message and how it is interpreted by ArduCopter.

So - how do you know what messages will work with ArduCopter? Look at it's source code. I recommend reading up especially on [GCS_Mavlink.cpp](https://github.com/diydrones/ardupilot/blob/master/ArduCopter/GCS_Mavlink.cpp) in the ArduCopter folder. This file contains most of the messages that are processed by ArduCopter. Common messages may be found in the [GCS_Mavlink](https://github.com/diydrones/ardupilot/tree/master/libraries/GCS_MAVLink) folder - in particular `GCS_Mavlink.cpp` and `GCS_Common.cpp`. In that folder.

But beware! Changes are made frequently to the Ardupilot code base. What you see there now may not actually be what's currently loaded on the copter. At the time of writing, it is running ArduCopter-3.3-rc10. You can checkout this version of source code from git to ensure that what you see matches exactly with what is running on your copter. This is the best way to ensure that what you write will actually work as intended.