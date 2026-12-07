# Smart Store

A self-checkout grocery store prototype running on a Raspberry Pi 5. Customers scan their whole basket at once with RFID, pay as members and receive their receipt by email. Store admins manage products and stock, view sales and customer reports, and monitor the store's fridges and room conditions from a live sensor dashboard.

School IoT project, built in four phases.

## Features

**For customers**
- Scan the whole basket at once with RFID tags
- Log in by scanning a membership card, or with email and password
- Members-only checkout with Quebec taxes (GST and QST)
- Loyalty points to earn and spend
- Receipts sent by email
- Purchase history with spending charts, item search and price-change history

**For admins**
- Product and stock management
- Live, colour-coded inventory
- Sales and customer activity reports with charts and PDF export
- Store sensor dashboard: fridge temperature and humidity, alert limits, fan control and email alerts
- Bluetooth room sensor showing temperature, humidity, light level and motion

## Technologies

**Software**
- Python, Flask, SQLAlchemy
- SQLite
- HTML, CSS, JavaScript
- MQTT (Mosquitto)
- reelyActive Pareto Anywhere and barnowl-hci (Bluetooth Low Energy)
- Socket.IO
- Gmail (SMTP and IMAP) for receipts and alerts
- bcrypt and signed login tokens for security
- html2pdf.js for PDF reports

**Hardware**
- Raspberry Pi 5
- UHF RFID reader and tags
- ESP32 with DHT11 temperature and humidity sensors
- DC motor fan
- Minew MSP01 Bluetooth sensor (temperature, humidity, light, motion)

**Setup**
The following steps prepare a Raspberry Pi to run the project, in the order of the development phases.
-Phase 1: Web application and GPIO
  Create and activate a Python virtual environment for the project:
  python3 -m venv venv
  source venv/bin/activate
  Install Flask (web framework), Flask-SQLAlchemy (database) and bcrypt (password hashing):
  pip install flask flask-sqlalchemy bcrypt
  Install the GPIO library that controls the lights and, later, the fan:
  pip install RPi.GPIO
  SQLite comes with Python, so no installation is needed.
  Run the application from the IotProject folder:
  python app.py
-Phase 2: MQTT, ESP-32 and email
  Install the Mosquitto MQTT broker and start it automatically:
  sudo apt install -y mosquitto mosquitto-clients
  sudo systemctl enable mosquitto.service
  sudo systemctl restart mosquitto.service
  Allow the ESP-32 to connect from the network by adding these two lines to /etc/mosquitto/conf.d/local.conf, then restarting Mosquitto:
  listener 1883
  allow_anonymous true
  Install the Python MQTT client:
  pip install paho-mqtt
  Install the Arduino IDE and add ESP-32 support, following the ESP-32 tutorial in section 3.3.
  In the Arduino IDE Library Manager, install PubSubClient (MQTT) and the DHT sensor library by Adafruit.
  Upload IotProject/Hardware/sensor.ino from the repository to the ESP-32, after setting the Wi-Fi name, password and the Pi's IP address.
  For email, turn on 2-Step Verification in the Gmail account and create an App Password. SMTP and IMAP are built into Python, so no installation is needed.
-Phase 3: RFID reader
  Install pyserial to read the RFID reader over USB:
  pip install pyserial
  Load the USB serial driver for the reader, using the commands in IotProject/cmd.txt:
  sudo modprobe usbserial
  echo "0483 5750" | sudo tee /sys/bus/usb-serial/drivers/generic/new_id
-Phase 4: Bluetooth room sensor
  Install the Socket.IO client that receives the live sensor readings:
  pip install "python-socketio[client]"
  Set up Pareto Anywhere and barnowl-hci by following the Pareto Anywhere on a Raspberry Pi tutorial in section 3.3.
  Start Pareto Anywhere before the web app. Its page is at http://localhost:3001.
