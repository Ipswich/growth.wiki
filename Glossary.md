# Schedule Types
There are currently four schedule types in growth. Schedule types are loosely defined as the set of circumstances that trigger a given event.

### Time
Time schedules are triggered at a specific time, once per day.

### Sensor
Sensor schedules are triggered when the associated sensor crosses the specified threshold.

### Periodic
Periodic schedules follow a specific periodic pattern with an initial start time, duration, and repeat timeout. They are initially triggered at the start time, turning on at the start of the duration and off at the end; the schedule will then repeat itself after the repeat timeout has elapsed.

### Manual
Manual schedules are executed immediately.
___

# Event Types
There are currently three event types in growth. Event types are the action that a schedule triggers.

### Output On
Turns an output on. If there is an output value, this also regulates the output to this value.

### Output Off
Turns an output off.

### Warn
Sends an email to the user who set the schedule. This requires a sender email account to be added to the config file.
___

# Miscellaneous

### Sensor
An input attached to the Arduino, which reports environmental data to the software for controlling the system.

### Output 
An output attached to the Arduino, which is to be controlled by the system.

### PWM
Pulse-Width Modulation. A method to control power in a circuit by rapidly opening and closing a switch to regulate how much power is passed through the circuit. 