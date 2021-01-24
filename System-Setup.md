## Initial System Setup
There are three parts to setting up the system: setting up the software to run automatically, the initial Sensors and Outputs, and the configuration file.

### Software Persistence
To keep the software running continuously and automatically, it is convenient to configure a service using systemd. From the growth directory, run `sudo cp ./startup/growth.service /etc/systemd/system/growth.service` to copy the service to the services folder. To enable the service, run `sudo systemctl enable growth.service && sudo service growth start`.

At this point the software should be running; navigate to `<your server's IP>:26420` to confirm.

### Sensors, Outputs, And Users

While the server should be functional and running, the database is still empty and must have a user, sensors, and outputs added.

When you navigate to the growth website, at the bottom of the page in the footer is a `settings` link. Clicking on this will bring you to several forms that can be used to add output types, outputs, sensors and users. If this is the first time a user has visited the settings page, you will be prompted to setup a login prior to having access to these forms.

##### Please note that, with the exception of adding users, changes will not take effect until the software is restarted. Click `restart server` to terminate the server; systemd or other process management tools should then able to restart the server.

#### Output Types
Output Types define a kind of output; each output must have a type. And output type has three defining properties: a type, PWM, and PWM inversion.
#### Outputs
Outputs define an individual output for the system. Each output has a type, order, name, and description. Order is purely cosmetic, and dictates the order in which outputs will appear in the app in descending order, with 0 at the bottom.
#### Sensors
Sensors define an individual input device for the system. A sensor has a type, unit, location, model, protocol, address and hardwareID. Each sensing unit on a chip should be given its own sensor in the software, with a common hardwareID. For example, the BME280 contains humidity, pressure, and temperature sensors on a single chip; this would be three individual sensors all with the same hardwareID. Additionally, the address field is largely unused - this is primarily for replacing sensors (DS18B20), or adding sensors with a known address
#### Users
A user is required to access the settings page or make changes to the system. This form facilitates adding additional users.

When adding sensors and outputs, please keep in mind:
* Outputs and Sensors are mapped to the Arduino in the order that they are entered in the database.
* Likewise, variable strength Outputs will have their PWM pins mapped according to the order that they are stored in in the database.

Practically, what this means is that when the server reads devices from the database, it reads them in a queued order. Adding a new device adds it to the end of that queue; a newly added device will take the next available pin. As such, if you remove/disable a device in the database, the devices entered after it will move down a pin, filling in the created hole.

### Configuration file
1. Run growth server: `npm start`
2. When you run the growth server for the first time, it will check the config to ensure that critical values have been added. If the board, database password, or jwt_secret have not been changed from their default values, the server will prompt you to populate their values and update the config for you. Additionally, the config check also checks if an email account has been entered for the warn function, and will similarly prompt you and update the config accordingly. If you do not add an email account, there is also an option to disable future email account checks for seamless starts.

For more information regarding the config file, click [here](https://github.com/Ipswich/growth/wiki/Configuration-Files#Config).
