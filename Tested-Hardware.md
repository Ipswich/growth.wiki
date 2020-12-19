Growth was designed to be run on compact electronics, with the intent of being run on site, in location. As such, it was built on a Raspberry Pi with an attached Arduino. Functionally, the Raspberry Pi does the heavy lifting: it runs the web server, the database, and handles all of the data processing. The Arduino functions as a reprogrammable interface for sensors and outputs. Beyond the computational hardware, growth requires additional hardware to control and regulate the outputs and sensors.

### Computational
* Raspberry Pi 4 2GB - Handles data processing, persistent storage, and web server functionality
* Arduino Mega 2560 - Provides interface for outputs and sensors
### Outputs
* Relays (SRD-05VDC-SL-C) - On/Off control of outputs
* Opto-isolators (PC817X) - PWM control of low voltage control circuits
* MOSFETS (RFP30N06LE) - Control of higher current DC power supply
### Sensors
Note that some sensors have multiple types on a single chip. A sensor with multiple types should have each type be added as its own row in the database with each entry using a common hardwareID.
|Manufacturer|Model|Type|Protocol|
|--- | --- | ---| --- |
|Maxim|DS18B20|Temperature|ONEWIRE|
|Bosch|BME280|Temperature/Pressure/Humidity|I2C|