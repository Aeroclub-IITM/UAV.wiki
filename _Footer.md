**WHY DO WE NEED AN FC?**


 Usually, when it comes to controlling a model boat or plane, the pilot has
absolute, precise control over the motor. A nudge of the throttle translates to a
proportional increase in RPM.

The distinction with multi-rotors is that no human is capable of controlling the
rotational speeds of three or more motors simultaneously with enough precision
to balance a craft in the air. This is where flight controllers come into play.

The flight controller (a.k.a FC) is the brain of the aircraft. It’s a circuit board
with a range of sensors that detect movement of the drone, as well as user
commands.

**FUNCTIONS OF AN FC**

Its function is to direct the RPM of each motor in response to input. A
command from the pilot for the multi-rotor to move forward is fed into the flight
controller, which determines how to manipulate the motors accordingly.
Most flight controllers employ basic sensors such as Gyro (Gyroscopes) and Acc
(Accelerometer) to supplement their calculations. Some FC include more
advanced sensors such as Barometer (barometric pressure sensors) and
magnetometer (compass).

The FC is also a hub for other peripherals, such as GPS, LED, LIDAR,Sonar sensor
etc.

The backbone of a FPV Drone Flight Controller is the PID control loop in the
software used to maintain quadcopter stability during flight. PID stands for
‘proportional, integral and derivative’ which are calculus terms related to the
magnitude, area, and gradient of a curve respectively. Tuning these three P, I, and
D gains properly drastically increases the stability and responsiveness of a craft.

**FIRMWARE**

Firmware is a software program permanently etched into a hardware device
such as a keyboards, hard drive, BIOS, or video cards. It is programmed to give
permanent instructions to communicate with other devices and perform functions
like basic input/output tasks. Firmware is typically stored in the flash ROM (read
only memory) of a hardware device. It can be erased and rewritten.

Two popular choices for firmware for an FC are ArduPilot and PX4(for MAVLINK
protocol).

The key differentiation is with the software license. PX4 uses BSD while
ArduPilot uses GPL. This makes PX4 more attractive for commercial use since you
dont need to make your modifications open source. With ardupilot, any changes
need to be shared as open source.