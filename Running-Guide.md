After setting up the project, you can easily run the system in these steps:

## 0) Broker
Depends on your broker service, but it's probably always running so you don't need to do anything.

## 1) Peripheral Nodes
Just connect them to a power source and turn them on.

## 2) Server

Just run these commands:

```bash
$ cd where/server/directory/is
$ source venv/bin/activate
(venv)$ export FLASK_APP=src
(venv)$ export FLASK_DEBUG=1
(venv)$ flask run
```

## 3) Raspberry Pi 

Just run these commands:

```bash
$ cd where/raspberry/directory/is
$ source venv/bin/activate
(venv)$ export FLASK_APP=src
(venv)$ export FLASK_DEBUG=1
(venv)$ flask run
```

If you want to test the Raspberry Pi code in the same computer as server is running on, you need to run this command to start flask:
```bash
flask run --port 5001
```

### Troubleshoot Raspberry Pi
- In case of getting errors regarding to `numpy`, please check out [this link](https://numpy.org/devdocs/user/troubleshooting-importerror.html) to fix the errors.
- In case of getting errors for other packages, try uninstalling and reinstalling them in pip3.