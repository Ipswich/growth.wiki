The configuration files contain global variables for the server. Some of the values may be modified safely, others less so.

## Config
config.js is the main configuration file for growth. It dictates all of the server's global settings can be controlled from this file. Settings which may have a reason to change will be expanded on below.
| Setting | Description |
| --- | --- |
| board | board determines which pinout will be loaded into the server. See [Board Mappings](https://github.com/Ipswich/growth/wiki/Configuration-Files#Board-Mappings) for more details. `Default: "null"` |
| web_data | Points to the file that contains the web content for the website. See [Web Data](https://github.com/Ipswich/growth/wiki/Configuration-Files#Web-Data) for more details. `Default: "./web-data-config.json"`|
| database.host | Host address for the database server. `Default: "localhost"` |
| database.user | Username for logging into database server. `Default: "growth_admin"` |
| database.password | Password for logging into database server. `Default: "null"` |
| database.database | The database for the server to use. `Default: "growth"` |
| nodemailer_setup_warn | Whether the user should be prompted to update nodemailer in setup `Default: true`|
| nodemailer.service | The maintainer of the account specified in nodemailer.auth. See [here](https://nodemailer.com/smtp/well-known/) for a list of commonly used services. `Default: "null"` |
| nodemailer.auth | The account credentials that the server should use to login and send warning emails. `Default: "null"` |
| node_port | The port that the server listens to. `Default: 26420` |
| log_interval | How frequently the server logs sensor data (in milliseconds). `Default: 60000` |
| relay_toggle_prevention | When set to true, relay_toggle_prevention initializes the first output pin to interrupt the relay power supply until the system has initialized. For relays with an active low, this prevents them from actuating during startup, ensuring that outputs do not get unintentionally triggered. `Default: true` |
| jwt_secret | This is the key used to encrypt JWT for authenticated sessions. `Default: "null"` |
| jwt_expiration_time | How long authentication lasts (in seconds). For security reasons, this should be kept low. `Default: 1800` |

## Board Mappings
board_mappings.js contains data pertaining to pin mappings for each board. This file is referenced by the main configuration file as to what board data to load when the server initializes. The following list is inclusive of all boards that have been tested, and the value that should be referenced in the main configuration file.
| Board | Config Reference|
| --- | --- | 
| ATMega 2560 | "mega" |

## Web Data
web-data-config.js contains data pertaining to the content of the website. Thus far, it's only the title.
