The configuration files contain global variables for the server. Some of the values may be modified safely, others less so.

## Config
config.js is the main configuration file for growth. It dictates all of the server's global settings can be controlled from this file.
| Setting | Description |
| --- | --- |
| board | board determines which pinout will be loaded into the server. See [Board Mappings](https://github.com/Ipswich/growth/wiki/Configuration-Files#Board-Mappings) for more details

## Board Mappings
board_mappings.js contains data pertaining to pin mappings for each board. This file is referenced by the main configuration file as to what board data to load when the server initializes. The following list is inclusive of all boards that have been tested, and the value that should be referenced in the main configuration file.
| Board | Config Reference|
| --- | --- | 
| ATMega 2560 | mega |

## Web Data
web-data-config.js contains data pertaining to the content of the website. Thus far, it's only the title.
