# Schedule Types
There are currently four schedule types in growth. Schedule types are loosely defined as the set of circumstances that trigger a given event.

### Time
Time schedules are triggered at a specific time, once per day.

### Sensor
Sensor schedules are triggered when the associated sensor crosses the specified threshold. These will not run more than once per minute.

### Periodic
Periodic schedules follow a specific periodic pattern with an initial start time, duration, and repeat timeout. They are initially triggered at the start time, turning on at the start of the duration and off at the end; the schedule will then repeat itself after the repeat timeout has elapsed.

### Manual
Manual schedules are executed immediately.

# Event Types
There are currently three event types in growth. Event types are the action that a schedule triggers.

### Output On
Turns an output on. If there is an output value, this also regulates the output to this value.

### Output Off
Turns an output off.

### Email Warn
Sends an email to the user who set the schedule. This requires a sender email account to be added to the config file.

### Python Script
Runs a python script. To add scripts, place them in the `./scripts` folder.

# SQL Commands

### addNewOutputType(outputTypeName, PWM, PWMInversion, enabled)
This is used to add a new output type, which defines the characteristics of an output.
| Parameter | Accepted Values | Purpose |
| --- | --- | ---|
|`outputTypeName`| String of 32 characters or less. | Referenced by an output to inherit PWM values.|
|`PWM`| 1/0 or true/false. | If set to true, gives the associated outputType a PWM Pin.|
|`PWMInversion`| 1/0 or true/false. | If set to true, inverts the PWM scale. Many devices scale up as voltage decreases; this value inverts PWM values, such that 100% PWM be voltage low, and 0% PWM would become voltage high.
|`enabled`| 1/0 or true/false. | If set to true, enables this outputType for selection by outputs. Not implemented.
### addNewOutput(outputTypeName, name, description)
| Parameter | Accepted Values | Purpose |
| --- | --- | ---|
|`outputTypeName`| A valid outputType entered by `addNewOutputType`.| Ties a specific output to a type, inheriting its PWM and PWMInversion values.
| `outputName` | String of 64 characters or less. | Used to identify an output and label it in the system. |
| `description` | String of 128 characters or less. | Used to describe an output. |
### addNewSensor(sensorModel, sensorType, location, units, hardwareID, protocol, address)
| Parameter | Accepted Values | Purpose |
| --- | --- | ---|
|`sensorModel`| String of 64 characters or less.| Used to identify sensor drivers. Many sensors can use a generic driver, but some require specific drivers based on their model.|
|`sensorType`| String of 32 characters or less.| References a sensorType added during the initial setup.|
|`location`| String of 64 characters or less.| Used to locate and reference a specific sensor.|
|`units`| String of 16 characters or less.| Used to quantify sensor outputs, as each sensor reports data in different units.|
|`hardwareID`| Integer. | Used to associate sensors on the same chip; some chips (e.g. BME280) have multiple types of sensors on each chip. This value identifies that they all exist on the same hardware.|
|`protocol`| String of 32 characters or less. | There are a variety of ways for devices to communicate with sensors (e.g. I2C, ONEWIRE, ANALOG). This ensures that the appropriate method is used. Leave blank if no specific protocol.
|`address`| String of 64 characters or less. | Address for the given sensor. Many sensors do not have an address. One-wire devices will automatically be updated by the software. Generally speaking, leave blank. 

Tested sensors can be found [here](https://github.com/Ipswich/growth/wiki/Tested-Hardware#Sensors).
### addNewUser(username, passhash, email)
| Parameter | Accepted Values | Purpose |
| --- | --- | ---|
|`username`| String of 32 characters or less. | Used to authenticate and identify a user.|
|`passhash`| String of 60 characters or less. | Used to authenticate and identify a user. This value is a bcrypt hash with 10 salt rounds. [This](https://bcrypt-generator.com) is a useful tool for generating hashes.|
|`email`| String of 255 characters or less. | This is the email address that will be sent a warning if the user creates a warn event.|
# Miscellaneous

### Sensor
An input attached to the Arduino, which reports environmental data to the software for controlling the system.

### Output 
An output attached to the Arduino, which is to be controlled by the system.

### PWM
Pulse-Width Modulation. A method to control power in a circuit by rapidly opening and closing a switch to regulate how much power is passed through the circuit. 

