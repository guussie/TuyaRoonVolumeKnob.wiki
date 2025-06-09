Welcome to the TuyaRoonVolumeKnob wiki!

Setting up the Raspberry Pi and the Tuya Smart Knob to control the volume of a Roon Zone.

# Installing zigbee2mqtt

## Step 1: Install Dependencies

    sudo apt update
    sudo apt upgrade -y
    sudo apt install -y git make g++ gcc nodejs npm

## Step 2: Install Zigbee2MQTT

    # Create directory and set permissions
    sudo mkdir /opt/zigbee2mqtt
    sudo chown -R ${USER}: /opt/zigbee2mqtt
    
    # Clone the repository
    git clone --depth 1 https://github.com/Koenkk/zigbee2mqtt.git /opt/zigbee2mqtt
    
    # Install dependencies
    cd /opt/zigbee2mqtt
    npm install

## Step 3: Configure Zigbee2MQTT

    nano /opt/zigbee2mqtt/data/configuration.yaml

You can find a basic yaml file on the code page. You have to update according to your needs.

You will need to find the path to your controller. You can find is with this command:

    ls /dev/tty*

In my case, the path was /dev/ttyUSB0, but your controller might have a different path.

## Step 4: Create a Systemd Service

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

## Step 5: Pair the Tuya Smart Knob

Check the logs to confirm Zigbee2MQTT is running:

    journalctl -u zigbee2mqtt.service -f

Put your Tuya Smart Knob in pairing mode (usually by holding a button).
The device should appear in the logs when paired, but also in the zigbee2mqtt web interface.

You can access the web interface as follows:

    mytuyaknob.local:8080 # replace mytuyaknob.local with the actual name or the IP address of your Raspberry Pi

<img width="1468" alt="image" src="https://github.com/user-attachments/assets/6e5c6375-e962-4218-a7db-a5b9a7604892" />

## Step 6: Install MQTT Broker

    sudo apt install -y mosquitto mosquitto-clients
    sudo systemctl enable mosquitto
    sudo systemctl start mosquitto

# Create the Roon Extension

## Step 7: create a Python script to handle the volume control

    mkdir ~/tuya-volume-control
    cd ~/tuya-volume-control

    sudo nano tuya_roon_robust.py

Paste the code from the tuya_roon_robust.py file on the code page.

Make the file executable:

    chmod +x ~/tuya_roon_robust.py

You will need to run the Python script in a virtual environment, and install some dependencies:

    python3 -m venv ~/venv
    source ~/venv/bin/activate

Install dependencies:

    pip install paho-mqtt
    pip install requests
    pip install roonapi
    pip install flask

Run the Python script to check for any errors:

    python tuya_roon_robust.py

When the application is running, head over to your Roon app and enable the Extension under Setting-Extensions.

Now open a web browser and open the web interface for the Roon Extension:

    mytuyaknob.local:8081 # replace mytuyknob.local with the actual name or the IP address of your Raspberry Pi

Select the correct Roon Zone.

Now you should be able to control the selected Roon Zone with the Tuya knob.

## Step 8: Run the Roon Extension automatically at startup

    cd /etc/systemd/system
    sudo nano tuya-roon-controller.service

Paste the code below (or copy from the Code page)

    [Unit]
    Description=Tuya-Roon Volume Controller
    After=network.target
    Wants=network.target
    
    [Service]
    Type=simple
    User=pi
    Group=pi
    WorkingDirectory=/home/pi/tuya-roon-volume
    Environment=PATH=/home/pi/tuya-roon-volume/venv/bin:/usr/local/bin:/usr/bin:/bin
    Environment=PYTHONPATH=/home/pi/tuya-roon-volume
    Environment=PYTHONUNBUFFERED=1
    ExecStartPre=/bin/sleep 15
    ExecStart=/home/pi/tuya-roon-volume/venv/bin/python /home/pi/tuya-roon-volume/tuya_roon_robust.py
    Restart=always
    RestartSec=30
    StartLimitInterval=600
    StartLimitBurst=3
    
    # Logging
    StandardOutput=journal
    StandardError=journal
    SyslogIdentifier=tuya-roon-controller
    
    [Install]
    WantedBy=multi-user.target

Save the file (Ctrl-X, Y, Enter).

    sudo systemctl daemon-reload
    sudo systemctl start tuya-roon-controller

Make sure to activate the Extension in the Roon app and to choose the correct Roon Zone to control in the Extension web interface.

In case of a problem, check whether the service is running correctly:

    sudo systemctl status tuya-roon-controller


