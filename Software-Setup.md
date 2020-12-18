Growth was built on a Raspberry Pi, and so the following instructions are structured for that platform. That being said, it should be pretty much the same process regardless of platform. 

## MariaDB
1. Update and upgrade installed packages: `sudo apt update && sudo apt upgrade`
2. Install MariaDB: `sudo apt install mariadb-server`
3. After the package has been installed, secure and set up the database using `sudo mysql_secure_installation`, answering the prompts as necessary.
   * This completes the database installation - make note of your username and password for the next steps.
4. Once you've set up a root user, log into the mysql console `mysql -u <username> -p <password>`.
5. Create the database structure: `source <growth/SQL/schema.sql>`


## Arduino
By default, the Arduino has no way to communicate with the javascript that runs the web server. To solve this, we use [ConfigurableFirmata](https://github.com/firmata/ConfigurableFirmata).

1. Download and install the Arduino IDE (https://www.arduino.cc/en/software)
2. After installation has completed, open up the Arduino IDE and plug in your Arduino board.
   * You may need to select which board your IDE is connected to: `Tools > Port`
   * You may need to select which board your IDE is compiling for: `Tools > Board`
3. Once you've launched the IDE and have it connected to your board, go to `Sketch > Include Library > Manage Libraries` then search for "ConfigurableFirmata" and click on `Install` after selecting ConfigurableFirmata from the provided list.
4. Now that ConfigurableFirmata is installed, navigate to the ConfigurableFirmata example sketch by navigating to `File > Examples > ConfigurableFirmata > ConfigurableFirmata`
5. Upload the sketch to your board by selecting `Sketch > Upload`

## growth
1. Clone the latest version from github to your system: `git clone https://github.com/Ipswich/growth.git`
2. Install dependencies: `cd growth && npm install`
3. Run `SQL/schema.sql` on the MariaDB to create database structure.
4. Run `SQL/default_data.sql` on the MariaDB to load default output types, schedule types, events, sensor types, and user. 
5. Create (or update) config.json. If it doesn't exist, config.json will be copied from default_config.json upon running the app for the first time. 
   * Update the following lines with your board information:
       * `"board": "mega"`
   * Update the following lines with your database information:
       * `"host": "localhost"`
       * `"user": "null"`
       * `"password": "null"`
   * (optional) Update the following lines for "warn" functionality:
       * `"service": "gmail"` (see [here](https://nodemailer.com/smtp/well-known/) for list of services)
       * `"user": "null"`
       * `"pass": "null"`    
6. Add a user by running stored procedure `addNewUser(username, hash, email)` on database
    * hash is computed using bcrypt with 10 salt rounds. ([bcrypt-generator.com](bcrypt-generator.com))