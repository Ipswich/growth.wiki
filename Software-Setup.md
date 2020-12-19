Growth was built on a Raspberry Pi, and so the following instructions are structured for that platform. The Arduino is best setup on a full computer.

## The Arduino
1. Download and install the Arduino IDE (https://www.arduino.cc/en/software)
2. After installation has completed, open up the Arduino IDE and plug in your Arduino board.
   * You may need to select which board your IDE is connected to: `Tools > Port`
   * You may need to select which board your IDE is compiling for: `Tools > Board`
3. Once you've launched the IDE and have it connected to your board, go to `Sketch > Include Library > Manage Libraries` then search for "ConfigurableFirmata" and click on `Install` after selecting ConfigurableFirmata from the provided list.
4. Now that ConfigurableFirmata is installed, navigate to the ConfigurableFirmata example sketch by navigating to `File > Examples > ConfigurableFirmata > ConfigurableFirmata`
5. Upload the sketch to your board by selecting `Sketch > Upload`

## Growth (Part 1: Software)
1. Clone the latest version from github to your system: `git clone https://github.com/Ipswich/growth.git`
2. Install dependencies: `cd growth && npm install`

## MariaDB
1. Connect your server, and update and upgrade installed packages: `sudo apt update && sudo apt upgrade`
2. Install mariaDB/MySQL: `sudo apt install mariadb-server`
3. After the package has been installed, set up and secure the database using `sudo mysql_secure_installation`, answering the prompts as necessary.
   * This completes the database installation. The next steps require the growth SQL schema.
4. Once you've set up the root user, log into the mysql console: `mysql -u root -p`, then enter the password.
5. Create the database structure by running the schema on the MySQL server: `SOURCE ./SQL/schema.sql`
6. Add the default data to the database: `SOURCE ./SQL/default_data.sql`
7. Create a user for the web server by running the following on the MySQL server: `CREATE USER 'growth_admin'@'localhost' IDENTIFIED BY '<different_password>';`
   * This is the account with which the server will access the database - make note of your password. This will need to be updated in the config.
8. Grant the newly created user rights to the growth database: `GRANT ALL PRIVILEGES ON growth.* TO 'growth_admin'@'localhost';`
9. Done! Enter `exit;` into the MySQL prompt to leave.
### phpmyadmin (optional)
1. Now that the database server has been installed, phpmyadmin can be installed as a web interface: `sudo apt install phpmyadmin`
   * There will be prompts asking for user input. Apache2 is the default web server, and is what is recommended. It will also ask you to define a root password for phpmyadmin; this can be the same as the one you entered previously, but for security reasons, it is wise to use a different one.
2. After phpmyadmin is installed, it must be configured to run on the web server. To do this, we must add phpmyadmin to the list of things the web server is hosting. Open the config file through `sudo nano /etc/apache2/apache2.conf`, and add `Include /etc/phpmyadmin/apache.conf` to the end of the file. Save and exit, pressing `ctrl+x`, then `ctrl+y`, and finally `return`.
3. Restart the web server service to make these changes take effect: `sudo service apache2 restart`.
4. Navigate to `<your_raspberry_pi's_IP address>/phpmyadmin`, and login using the `growth_admin` account you created above. This should confirm that phpmyadmin is working.


## Growth (Part 2: Config)
1. Create (or update) `growth/config/config.json`. If it doesn't exist, config.json will be copied from default_config.json upon running the app for the first time.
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

---

At this point, growth should be functional, but empty. Click [here](#) to go to System Setup.


2. Add a user by running stored procedure `addNewUser(username, hash, email)` on database
    * hash is computed using bcrypt with 10 salt rounds. ([bcrypt-generator.com](bcrypt-generator.com))

