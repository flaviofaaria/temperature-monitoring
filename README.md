# Raspberry Pi Temperature Monitoring

A prototype for reading temperatures from a DS18B20 sensor on a Raspberry Pi, displaying live readings, and sending email when a reading reaches a configured limit.

## Components

- `rasptemp/read_temp.py` reads the Linux 1-Wire sensor file and prints degrees Celsius.
- `rasptemp/temp.php` runs the Python script and refreshes the displayed reading every two seconds.
- `rasptemp/index.html` provides the alert form. `rasptemp/tempenviar.php` polls readings and sends alerts through PHPMailer.

## Local setup

1. Connect the sensor and enable 1-Wire on the Raspberry Pi. Confirm the sensor has its own `w1_slave` file under `/sys/bus/w1/devices/`.
2. Set the sensor directory in `read_temp.py`. From `rasptemp/`, run `python read_temp.py` and check that it prints a temperature. The script expects the 1-Wire modules to be available and invokes `modprobe`.
3. Serve `rasptemp/` locally using PHP, with `exec` enabled and `python` on the PHP process's PATH. Open `temp.php` to verify the display.
4. For email testing, use the bundled PHPMailer dependency or install the locked dependencies with `composer install` from `rasptemp/`. Configure the SMTP server, credentials, and sender in a local copy of `tempenviar.php`. Keep real credentials out of Git.

## Limitations

The sensor path and SMTP settings require manual configuration. The alert handler polls within an HTTP request, so execution and web server timeouts can interrupt it. Use a local test environment.

The bundled PHPMailer code includes its own license in `rasptemp/vendor/phpmailer/phpmailer/LICENSE`.
