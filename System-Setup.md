As of this writing, there is no built-in way to setup the system; it all must be done through a MySQL interface. PhpMyAdmin is highly recommended.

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

Once the config file has been filled out, the software should run if started. However, the database is still empty and must have sensors and outputs added. As there is currently no interface to add sensors or outputs, first configuration is most easily done by creating a SQL script which contains all of your sensors, outputs, and users. An example script is present in `growth/SQL/example_setup.sql`.

When adding sensors and outputs, please keep in mind:
* Outputs and Sensors are mapped to the Arduino in the order that they are entered in the database.
* Likewise, variable strength Outputs will have their PWM pins mapped according to the order that they are stored in in the database.

Practically, what this means is that when the server reads devices from the database, it reads them in a queued order. Adding a new device adds it to the end of that queue; a newly added device will take the next available pin. As such, if you remove/disable a device in the database, the devices entered after it will move down a pin, filling in the created hole.

There are four stored procedures in the MySQL database that should be used to setup the system:
* `addNewOutputType(outputTypeName, PWM, PWMInversion, enabled)`
* `addNewOutput(outputTypeName, name, description)`
* `addNewSensor(sensorModel, sensorType, location, units, hardwareID, protocol)`
* `addNewUser(username, passhash, email)`

If phpMyAdmin has been installed, these can be accessed and run through the `routines` tab in the phpMyAdmin interface.

The stored procedures used in the script are explained [here](https://github.com/Ipswich/growth/wiki/Glossary#SQL-Commands).