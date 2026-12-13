# Robot Arm Control Panel

A web panel for setting six robot arm motor angles (0-180) and storing them in a MySQL database.

**Built with:** HTML, CSS, JavaScript, PHP, MySQL

## Features
- Six sliders with live values
- Save a position to the database
- Show the latest saved position

![Control panel](panel.png)

## Run locally
1. Start Apache and MySQL (for example with XAMPP).
2. Import `database_motor.mysql` in phpMyAdmin.
3. Copy this folder into `htdocs` and open `motor.htm` through `http://localhost`.

This project covers the web interface and database. It does not drive physical hardware.
