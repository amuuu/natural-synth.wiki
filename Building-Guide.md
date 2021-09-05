Natural is made of multiple parts that are connected remotely via the internet. In order to build natural, you have to build each piece one by one.

## 0) Get the project

Download or clone the project.

## 1) Broker
Broker is what connects all of the remote parts of this system. But we don't need to make one ourselves. Many services are already available.

1) Choose a broker service of your preference. We recommend [HiveMQ](https://www.hivemq.com/).
2) After making an account there, you'll get an address for the broker server.
3) Then you need to make a user account for each one of your nodes. They need their username and password to get connected to the network

## 2) Server

The server is built with Flask. The UI is made with bootstrap, jQuery, and AJAX.

1) To get it ready for use, you only run these commands:

```bash
$ cd where/server/directory/is
$ python3 -m venv venv
$ source venv/bin/activate
(venv)$ pip3 install -r requirements.txt
```

2) Go inside the `.env` file and enter the MQTT settings for the node you made for the server.

## 3) Peripheral Node

Currently there are only codes available for ESP8266 devices. Wemos D1 chips have been tested the most.

0) Get the [Arduino IDE](https://www.arduino.cc/en/software/). 
1) Download board package for ESP8266. Look at [this link](https://support.arduino.cc/hc/en-us/articles/360016119519-How-to-add-boards-in-the-board-manager) for steps of installing a board package on the IDE.
2) Download the packages for `PubSubClient` and `ArduinoJson`. Look at [this link](https://www.arduino.cc/en/guide/libraries) for steps of installing library on the IDE.
3) Run the sketch inside the `peripheral-node` folder.
4) Set the board type to ESP8266.
5) Modify the beginning lines of code an enter the node settings.
6) Connect the board to computer. Choose the port in the IDE.
7) Hit Upload (Ctrl+U)
8) Repeat the steps 5-6-7 for each peripheral node that you have.

### Troubleshoot Uploading to ESP8266
If you get errors in uploading it's probably because one of these reasons:
- The needed packages aren't installed properly or some of them are missing. If they're installed, you can try uninstalling the one(s) not working and reinstall other versions of the package.
- You have chosen the target COM port on your computer wrong. Look at [this link](https://www.arduino.cc/en/Guide/ArduinoUno).
- The USB cable you're using might not be able to transfer data and is only for charging.
- Your board might be broken.

## 4) Processing Node

The setup of processing node is similar to the server.

1) You need to run these commands:

```bash
$ cd where/raspberry/directory/is
$ python3 -m venv venv
$ source venv/bin/activate
(venv)$ pip3 install -r requirements.txt
```

2) Go inside the `.env` file and enter the MQTT settings for the node you made for the raspberry node.

# Next Step
To run Natural, please look at the [next step](/funktional-stdo/natural-synth/wiki/Running-Guide).