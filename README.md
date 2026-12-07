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
 
## Setup
 
The following steps prepare a Raspberry Pi to run the project, in the order of the development phases.
 
### Phase 1: Web application and GPIO
 
Create and activate a Python virtual environment:
 
```bash
python3 -m venv venv
source venv/bin/activate
```
 
Install Flask, Flask-SQLAlchemy (database), bcrypt (password hashing) and the GPIO library (fan):
 
```bash
pip install flask flask-sqlalchemy bcrypt RPi.GPIO
```
 
SQLite comes with Python, so no installation is needed.
 
Run the application from the `IotProject` folder:
 
```bash
export SECRET_KEY="any-long-random-text"
python app.py
```
 
### Phase 2: MQTT, ESP32 and email
 
Install the Mosquitto MQTT broker and start it automatically:
 
```bash
sudo apt install -y mosquitto mosquitto-clients
sudo systemctl enable mosquitto.service
```
 
Allow the ESP32 to connect from the network, then restart Mosquitto:
 
```bash
echo -e "listener 1883\nallow_anonymous true" | sudo tee /etc/mosquitto/conf.d/local.conf
sudo systemctl restart mosquitto.service
```
 
Install the Python MQTT client:
 
```bash
pip install paho-mqtt
```
 
Install the [Arduino IDE](https://www.arduino.cc/en/software) and add ESP32 support ([tutorial](https://lastminuteengineers.com/esp32-arduino-ide-tutorial/)). In the Library Manager, install **PubSubClient** and the **DHT sensor library** by Adafruit.
 
Upload `IotProject/Hardware/sensor.ino` to the ESP32 after setting the Wi-Fi name, password and the Pi's IP address.
 
For email, turn on 2-Step Verification in the Gmail account and create an App Password. SMTP and IMAP are built into Python.
 
### Phase 3: RFID reader
 
Install pyserial and load the USB serial driver for the reader (commands also in `IotProject/cmd.txt`):
 
```bash
pip install pyserial
sudo modprobe usbserial
echo "0483 5750" | sudo tee /sys/bus/usb-serial/drivers/generic/new_id
```
 
### Phase 4: Bluetooth room sensor
 
Install the Socket.IO client that receives the live sensor readings:
 
```bash
pip install "python-socketio[client]"
```
 
Set up Pareto Anywhere and barnowl-hci by following the [Pareto Anywhere on a Raspberry Pi](https://reelyactive.github.io/diy/pareto-anywhere-pi/) tutorial. Start Pareto Anywhere before the web app; its page is at http://localhost:3001.
