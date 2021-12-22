# Getting started user guide

For this project you will need a RaspberryPI 4 with at least 2GB of memory, 16GB SD Card, Ethernet Cable or WIFI capability. Sensors: PIR motion sensor, some kind of button or touch sensor, a buzzer, 1x green led 1x yellow led and 1x red led. Some jumper cables and a breadboard. At last you will need some kind of camera (usb webcam is enough), if you want to use the Security camera feature.  

![gpio pins](https://github.com/Pecneb/RaspberryPI_MotionDetection/blob/master/gpiopinsraspberry4.jpg)

plug LED to pin 8  
plug GREEN LED to pin 10  
plug YELLOW LED to pin 11  
plug PIR to pin 12  
plug BUZZER to pin 13  
plug TOUCH sensor to pin 15  

These are the default gpio pin settings, but you can change them in `gpio_init.py` script.  


## Installing

The installing procedure can be done in console.  

If git is not already installed, install it.
> sudo apt-get update && sudo apt-get install git

You can either download the Program as a ZIP file or
> git clone https://github.com/Pecneb/RaspberryPI_MotionDetection.git

For running python programs it is a common practice to make a virtual environment.

### Creating virtual environment for 

Use the ./install.sh script or do it manually

#### Manual installation

### Installing dependencies

> $ sudo apt-get update && sudo apt-get upgrade  
> $ sudo apt-get install build-essential cmake pkg-config  
> $ sudo apt-get install libjpeg-dev libtiff5-dev libjasper-dev libpng-dev  
> $ sudo apt-get install libavcodec-dev libavformat-dev libswscale-dev libv4l-dev  
> $ sudo apt-get install libxvidcore-dev libx264-dev  
> $ sudo apt-get install libfontconfig1-dev libcairo2-dev  
> $ sudo apt-get install libgdk-pixbuf2.0-dev libpango1.0-dev  
> $ sudo apt-get install libgtk2.0-dev libgtk-3-dev  
> $ sudo apt-get install libatlas-base-dev gfortran  
> $ sudo apt-get install libhdf5-dev libhdf5-serial-dev libhdf5-103  
> $ sudo apt-get install libqtgui4 libqtwebkit4 libqt4-test python3-pyqt5  
> $ sudo apt-get install python3-dev  

### Create virtual environment

> $ wget https://bootstrap.pypa.io/get-pip.py  
> $ sudo python get-pip.py  
> $ sudo python3 get-pip.py  
> $ sudo rm -rf ~/.cache/pip  
> $ sudo pip install virtualenv virtualenvwrapper  
> $ nano ~/.bashrc  

Append following lines to .bashrc  

```shell
# virtualenv and virtualenvwrapper
export WORKON_HOME=$HOME/.virtualenvs
export VIRTUALENVWRAPPER_PYTHON=/usr/bin/python3
source /usr/local/bin/virtualenvwrapper.sh
```

Reload bashrc  

> $ source ~/.bashrc  

Create virtual environment  

> $ mkvirtualenv cv -p python3  

### Install Python modules

To install Python modules, use pip, python's packet manager.

>pip install -r requirements.txt

## Register for email notification

You can register your email on the webapp or use the  `registerAdmin.py` and `registerUser.py` modules on command line.

### Admin registration

The admin accounts email will be used to send the notifications from. (Make a gmail account for the RaspberryPI. Go to settings -> Security and turn on **Less secure app access**

```
usage: registerAdmin.py [-h] [--username USERNAME] --email EMAIL --password PASSWORD

Register Admin account to send notification emails from it.

optional arguments:
  -h, --help            show this help message and exit
  --username USERNAME, -U USERNAME
                        Optional argument. Default is Administrator
  --email EMAIL, -E EMAIL
                        This email will be used to send notification emails
                        from.
  --password PASSWORD, -P PASSWORD
                        Password of the email account. The program have to
                        access the account to send emails.
```

### User registration

Users will recieve the notifications to the email, they registered.

```
usage: registerUser.py [-h] [--username USERNAME] --email EMAIL

Register Admin account to send notification emails from it.

optional arguments:
  -h, --help            show this help message and exit
  --username USERNAME, -U USERNAME
                        Optional argument. Default is Administrator
  --email EMAIL, -E EMAIL
                        This email will be used to send notification emails
                        from.

```

### Web Registration

User accounts can be also registered on the http://SERVER_IP:5000/register webpage of the app.

## Starting the app

The `start.sh` script starts the 3 modules (sensors, security camera, webserver). To stop the sensors and the webserver press `Ctrl^C` and to stop the security camera press `q`. <-- these steps are only experimental, this is not ready to use in deployment.

### Manual start and stop

I tried using bash scripts to start and stop the program, but its not 100%. So i must research how to do that. Also i could use multithreading in python. There are many possibilities. For now it is the best to start the program manually.  
To do this first we should start the camera module. The & at the end puts the program in the background.  

```
python3 src/src_cam/main.py --input /dev/video0 &
```

With the `jobs -p` command you can list the running processes then with the `kill -9` command it can be stopped.  
For the webservert u can do the same, `python3 web/webserver.py` ...  

The `src/server.py` part of the program can be ran in the foreground.  
Just type `python3 src/server.py` then it starts, to stop it press Ctrl^C.

## Using the System

When the system alarm is started hold finger onto touch sensor for 2 secs, wait the led to turn green. Then the system goes to stand by mode, then it can be restarted with the touch sensor.