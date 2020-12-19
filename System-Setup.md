As of this writing, there is no built-in way to setup the system; it all must be done through a MySQL interface. Much recommended is phpMyAdmin, but the inclusion of its installation is a bit beyond the scope of this guide.

When adding sensors and outputs, please keep in mind:
* Outputs and Sensors are mapped in the order that they are entered in the database. Order of entry matters for pin out.
* Variable strength Outputs will have their PWM pins mapped according to the order that they are stored in in the database.

Functionally, what this means is that if you remove/disable an attached device in the database, the devices entered after it will change pins as well.

## Initial System Setup
There are two parts to setting up the system: the configuration file, and the initial Sensors and Outputs.

### Configuration file
1. Create (or update) `growth/config/config.json`. If it doesn't exist, config.json will be copied from default_config.json upon running the app for the first time. It is recommended to create this file before running the software for the first time.
   * Update the following line with your board information, acquired from [here](https://github.com/Ipswich/growth/wiki/Configuration-Files#Board-Mappings):
     ```
     {
      "board": "null"
       ...
     }
     ```
   * Update the following line with your database password:  
      ```
      "database": {  
        ... 
        "password": "null"
        ...
        }
      ``` 
   * Update the following line with a random string:  
      ```{  
        ... 
        "jwt_secret": "pleaseChangeMe"
        ...
        }
      ```  
   * (optional) Update the following lines for "warn" functionality. See [here](https://nodemailer.com/smtp/well-known/) for list of services. Both "user" and "pass" should have their values set to the respective credentials for an email account:       
      ```
      "nodemailer": {
        "service": "null",
        "auth": {
          "user": "null",
          "pass": "null"
        }
      }
      ```

For more information regarding this file, click [here](https://github.com/Ipswich/growth/wiki/Configuration-Files#Config)

### Sensors, Outputs, And Users

Once the config file has been filled out, software should run if started. However, the database is still empty and must have sensors and outputs emptied. As there is no interface to add sensors or outputs, first configuration is most easily done by creating a SQL script which contains all of your sensors, outputs, and users. An example script is present in `growth/SQL/example_setup.sql`.

## SQL Commands
There are four stored procedures in the MySQL database that should be used to setup the system:
* `addNewOutputType(outputTypeName, PWM, PWMInversion, enabled)`
* `addNewOutput(outputTypeName, name, description)`
* `addNewSensor(sensorModel, sensorType, location, units, hardwareID, protocol)`
* `addNewUser(username, passhash, email)`

If phpMyAdmin has been installed, these can be accessed and run through the `routines` tab in the phpMyAdmin interface.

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
### addNewSensor(sensorModel, sensorType, location, units, hardwareID, protocol)
| Parameter | Accepted Values | Purpose |
| --- | --- | ---|
|`sensorModel`| String of 64 characters or less.| Used to identify sensor drivers. Many sensors can use a generic driver, but some require specific drivers based on their model.|
|`sensorType`| String of 32 characters or less.| References a sensorType added during the initial setup.|
|`location`| String of 64 characters or less.| Used to locate and reference a specific sensor.|
|`units`| String of 16 characters or less.| Used to quantify sensor outputs, as each sensor reports data in different units.|
|`hardwareID`| Integer. | Used to associate sensors on the same chip; some chips (e.g. BME280) have multiple types of sensors on each chip. This value identifies that they all exist on the same hardware.|
|`protocol`| String of 32 characters or less. | There are a variety of ways for devices to communicate with sensors (e.g. I2C, ONEWIRE, ANALOG). This ensures that the appropriate method is used. Leave blank if no specific protocol.

Tested sensors can be found [here](https://github.com/Ipswich/growth/wiki/Tested-Hardware#Sensors).
### addNewUser(username, passhash, email)
| Parameter | Accepted Values | Purpose |
| --- | --- | ---|
|`username`| String of 32 characters or less. | Used to authenticate and identify a user.|
|`passhash`| String of 60 characters or less. | Used to authenticate and identify a user. This value is a bcrypt hash with 10 salt rounds. [This](https://bcrypt-generator.com) is a useful tool for generating hashes.|
|`email`| String of 255 characters or less. | This is the email address that will be sent a warning if the user creates a warn event.|