Welcome to the TuyaRoonVolumeKnob wiki!

Setting up the Raspberry Pi and the Tuya Smart Knob to control the volume of a Roon Zone.

# Installing zigbee2mqtt

Step 1: Install Dependencies

    sudo apt update
    sudo apt upgrade -y
    sudo apt install -y git make g++ gcc nodejs npm

Step 2: Install Zigbee2MQTT

    # Create directory and set permissions
    sudo mkdir /opt/zigbee2mqtt
    sudo chown -R ${USER}: /opt/zigbee2mqtt
    
    # Clone the repository
    git clone --depth 1 https://github.com/Koenkk/zigbee2mqtt.git /opt/zigbee2mqtt
    
    # Install dependencies
    cd /opt/zigbee2mqtt
    npm install

Step 3: Configure Zigbee2MQTT

    nano /opt/zigbee2mqtt/data/configuration.yaml

You can find a basic yaml file on the code page. You have to update according to your needs.

You will need to find the path to your controller. You can find is with this command:

    ls /dev/tty*

In my case, the path was /dev/ttyUSB0, but your controller might have a different path.

Step 4: Create a Systemd Service

    sudo nano /etc/systemd/system/zigbee2mqtt.service

Paste the code below:

    [Unit]
    Description=zigbee2mqtt
    After=network.target
    
    [Service]
    ExecStart=/usr/bin/npm start
    WorkingDirectory=/opt/zigbee2mqtt
    StandardOutput=inherit
    StandardError=inherit
    Restart=always
    User=pi
    
    [Install]
    WantedBy=multi-user.target

Enable and start the service:

    sudo systemctl enable zigbee2mqtt.service
    sudo systemctl start zigbee2mqtt.service

Step 5: Pair the Tuya Smart Knob

Check the logs to confirm Zigbee2MQTT is running:

    journalctl -u zigbee2mqtt.service -f

Put your Tuya Smart Knob in pairing mode (usually by holding a button).
The device should appear in the logs when paired.

Step 6: Install MQTT Broker

    sudo apt install -y mosquitto mosquitto-clients
    sudo systemctl enable mosquitto
    sudo systemctl start mosquitto

Step 7: create a Python script to handle the volume control

    mkdir ~/tuya-volume-control
    cd ~/tuya-volume-control

    sudo nano tuya_volume_control.py

Paste the code from the file on the code page.

Make the file executable:

    chmod +x ~/tuya_volume_control.py

You will need to run the Python script in a virtual environment, and install some dependencies:

    python3 -m venv ~/venv
    source ~/venv/bin/activate

Install dependencies:

    pip install paho-mqtt
    pip install requests
    pip install roonapi
    pip install flask

