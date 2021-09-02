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
1) Download board package for ESP8266
2) Download the packages for `PubSubClient` and `ArduinoJson`
3) Run the sketch inside the `peripheral-node` folder.
4) Modify the beginning lines of code an enter the node settings.
4) Connect the board to computer. Choose the port in the IDE.
5) Hit Upload (Ctrl+U)
6) Repeat the steps 4 and 5 for each peripheral node that you have.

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