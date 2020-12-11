Growth was designed to be run on compact electronics, with the intent of being run on site, in location. As such, it was tested on a Raspberry Pi with an attached Arduino. Functionally, the Raspberry Pi does the heavy lifting: it runs the web server, the database, and handles all of the data processing. The Arduino functions as a reprogrammable interface for sensors and outputs.

Beyond the core Raspberry Pi/Arduino computational hardware, growth requires additional hardware to control and regulate the outputs and sensors.
### Outputs
* Relays (SRD-05VDC-SL-C) - on/off control of outputs
* Opto-isolators (PC817X) - PWM control of low voltage control circuits
* MOSFETS (RFP30N06LE) - control of higher current DC power supply
### Sensors
* Maxim DS18B20 - one-wire temperature sensor
* Bosch BME280 - I2C temperature/humidity/pressure sensor