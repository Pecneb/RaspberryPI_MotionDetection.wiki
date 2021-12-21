
## Raspberry PI

### Raspberry PI 4

- Broadcom BCM2711, quad-core Cortex-A72 (ARM v8) 64-bit SoC @ 1.5GHz
- 2GB LPDDR4-3200 SDRAM
- 2.4 GHz and 5.0 GHz IEEE 802.11ac wireless, Bluetooth 5.0, BLE
- 2 USB 3.0 ports; 2 USB 2.0 ports.
- Raspberry Pi standard 40 pin GPIO header (fully backwards compatible with previous boards)
- 2 × micro-HDMI ports (up to 4kp60 supported)
- 2-lane MIPI DSI display port
- 2-lane MIPI CSI camera port
- 4-pole stereo audio and composite video port
- H.265 (4kp60 decode), H264 (1080p60 decode, 1080p30 encode)
- OpenGL ES 3.1, Vulkan 1.0

#### OS

> Raspberry PI OS / Raspbian

## Sensors

- 1x LED
- 1x PIR Motion Detector
- 1x BUZZER
- 1x Touch Sensor
- 1x Web Camera

## Setting up virtual environment

Follow these instructions to set up the virtual evnironment.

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

## Dependencies (Python libraries)

### Install dependencies

#### Libraries / Modules
click  
colorzero  
cycler  
Flask  
fonttools  
itsdangerous  
Jinja2  
kiwisolver  
MarkupSafe  
numpy  
packaging  
Pillow  
pyparsing  
python-dateutil  
setuptools-scm  
six  
tomli  
Werkzeug  

#### Install with his command command
> pip install -r requirements.txt

## Main idea

### `server.py` module: start the program on command line.  

```python
from gpio_init import PIR, init, cleanup, LED
import led_sensor as led
import RPi.GPIO as gpio
import alert
import time

gpio.setwarnings(False)

def main():
    # initialize the board pins
    init()
    
    # start main program loop
    try:
        # start pir sensor, and look out for any motion in room
        # when pir sends signal then start_alert is called
        while True:
            signal = gpio.wait_for_edge(PIR, gpio.RISING, timeout=2000)
            if signal == None:
                # red LED blinking if the program is on and there is no motion sensed
                led.on(LED)
                time.sleep(1)
                led.off(LED)
                time.sleep(1)
            else:
                # pir sensed motion so the alert sequence is started
                alert.start_alert()
    # the program can be shut down with Ctrl^C
    except KeyboardInterrupt:
        # reset pins
        cleanup()

if __name__ == "__main__":
    main()
```

### `raspberrypi_init.py`: server calls this module, and initialize GPIO pins for sensors.  

```python
import RPi.GPIO as gpio

"""
Here we can set up the gpio pins of the RaspberryPI.
The global variables below can be changed.
"""
LED = 8
GREEN = 10 
YELLOW = 11 
PIR = 12 
BUZZER = 13 
TOUCH = 15 

def init():
    print("Initialize board...")
    # set up the board mode
    gpio.setmode(gpio.BOARD)
    gpio.setwarnings(False)
    
    '''
    Here we set up the ports, which is gonna be in and out.
    '''
    gpio.setup(LED, gpio.OUT)
    gpio.setup(YELLOW, gpio.OUT)
    gpio.setup(GREEN, gpio.OUT)
    gpio.setup(PIR, gpio.IN)
    gpio.setup(BUZZER, gpio.OUT)
    gpio.setup(TOUCH, gpio.IN)
    print("Initialized!")

def cleanup():
    # reset board pins
    # the cleanup() function resets the pins status 
    print("Exiting...")
    gpio.cleanup()
    print("Exited successfully")
```

### `led_sensor.py`: main focus for this module, is to make the operation of leds easier.  

### `buzzer_sensor.py`: same as `led_sensor.py` just for the buzzer sensor.  

### `pimail.py`: class for sending email notifications.  

### `auth.py`: authenticate user with touch sensor, here we can follow trhu the authentication protocol  

```python
import RPi.GPIO as gpio
from gpio_init import LED, YELLOW, GREEN, TOUCH, BUZZER
import time
import led_sensor as led
import buzzer_sensor as buzzer
from notification import make_notif
from event import Event

def authenticate() -> bool:
    '''
    user have 10 seconds to authenticate,  
    then the system sends an email notification
    '''
    print("Authentication process started!")
    
    auth_success = False
    notification = Event()

    # touch sensor waits for finger print input for 10 sec
    signal = gpio.wait_for_edge(TOUCH, gpio.RISING, timeout=10000)
    # if no finger print was given send alert msg
    if signal == None:
        # send email notif if theres no signal
        print("Authentication failed, alert notification sent!")
        make_notif(notification, auth_success)
        return auth_success
    # continue auth process
    else:
        led.off(LED) # red led off
        led.on(YELLOW) # yellow led on
        
        # hold finger onto sensor for 2 seconds
        now = time.time()
        target = now + 2
        while now < target:
            if gpio.input(TOUCH) != gpio.HIGH:
                print("Authentication failed, alert notification sent!")
                led.off(YELLOW)
                make_notif(notification, auth_success)
                return auth_success
            time.sleep(0.5)
            now = time.time()

        # auth success
        auth_success = True
        make_notif(notification, auth_success)
        led.off(YELLOW) # yellow led off
        led.on(GREEN) # green led on
        print("Authentication success, welcome home!")
        print("Auth success msg sent!")
        time.sleep(2)
        led.off(GREEN)
        buzzer.off(BUZZER)
        return auth_success
```

### `notification.py`: send email notification about event detected, if person did or did not authenticate him-/herself.  

```python
from event import Event
from pimail import Email
from db_operations import admin2event, emails2event, add_event

def make_notif(notif : Event, auth_succ : bool):
    '''
    make_notif function takes notif argument, which is an Event object and auth_succ argument, which is bool
    '''
    notif.auth_success(auth_succ) # this sets the auth_success attribute, wheter the user authenticated or not
    title, msg = notif.create_notification()  # this creates the title and the body of the email notification message
    adminCreds = admin2event() # admin credentials being queried from the SQLite DB
    users = emails2event() # user emails being queried from the SQLite BD
    if adminCreds is None:
        '''
        Check wheter there is an admin user or not.
        '''
        return None
    adminEmail = adminCreds[0]
    adminPass = adminCreds[1]
    email = Email(adminEmail, title, msg, password=adminPass, to_emails=users) # create email object with the queried data
    email.sendmail_securely() # send email notification via SSL encryption
    add_event(notif._date, notif.getAuthInBit()) # add event to SQLite DB
    return True
```

### `registerAdmin.py`: register admin to database on command line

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

### `registerUser.py`: register user to database on command line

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

## SQLite

SQLite is an easy to use on premise SQL Database.  
SQLite can be programmed thru SQLite API calls.

Before using the program, run `db_conf.py` script.  
This initializes the Database to /sqlite/db/rpi.db.
It creates 2 tables, users and events. With `db_operations.py` the database can be accessed through python.

## Webpage

For the webpage, i used **[Flask](https://flask.palletsprojects.com/en/2.0.x/quickstart/)**. A python based web framework. The code for the webpage, can be found in the web/ directory. The js and css is in the static/ dir. In the templates/ are the html files. The `webserver.py` handles all the requests.

## Camera module

OpenCV computer vision library

### Modules:
  
  - `main.py`
      - The software can be started with the `main.py` file, that takes additional arguments.
  - `bgsub.py`
      - This module uses background subtraction to show motion.
  - `occupation.py`
      - This module helps with detecting motion.
  - `track_object.py`
      - Module for motion detection and motion tracking
  - `rec.py`
      - Easy to use video recording module with user guide.
  - `optical_flow.py`
      - Just an optical flow testing script, for later use.

### `main.py`

This is the user interface of the program. The user can specify the video source input, the algorithm of the background subtraction and the type of the motion detecting. And the library i have used for this, is `argparse`.

### `bgsub.py`

This is the brain of the program. The `main.py` module calls `bgsub.py` to start the whole process. `bgsub.py` takes agruments `bgsub(vsrc, algo)`. `vsrc` is the path to the video file or the camera. `algo` is the backgroundsubtraction algorythm, it can be MOG2 or KNN.

#### Using the Backgroundsubtractor classes:

```python

backSub = cv.createBackgroundSubtractorMOG2() # for MOG2

backSub = cv.createBackgroundSubtractorKNN() # for KNN

fgMask = backSub.apply(frame, learningRate=-1) # obtain forground mask of video stream

```

These constructors can take various arguments for fine tune your background subtraction quality. But they do the job without any arguments as well. `backSub.apply(frame, learningRate=-1)` frame: is a frame from the videolearningRate: specify the learning rate of background model (0 - 1), -1 is for automatically chosen learning rate

### VideoCapture

```python

capture = cv.VideoCapture(vsrc) # get stream from source
ret, frame = capture.read() # obtain frame from video stream
cv.imshow('VideoFrame', frame) # show the frame obtained from the videostream

```

### Optical Flow

For motion tracking, i used the Optical Flow algorithm with Lukas Kanade method. Optical flow is the pattern of apparent motion of image objects between two consecutive frames caused by the movement of object or camera. It is 2D vector field where each vector is a displacement vector showing the movement of points from first frame to second. Lucas-Kanade method takes a 3x3 patch around the point. So all the 9 points have the same motion. So now our problem becomes solving 9 equations with two unknown variables which is  over-determined. A better solution is obtained with least square fit method. 
To decide which points to track, we use cv.goodFeaturesToTrack(). We take the first frame, detect some Shi-Tomasi corner points in it, then we iteratively track those points using Lucas-Kanade optical flow.

#### Parameter to pass for Shi-Tomasi corner detection and Lucas Kanade optical flow

```python
    # params for ShiTomasi corner detection
    feature_params = dict( maxCorners = 100,
                           qualityLevel = 0.3,
                           minDistance = 7,
                           blockSize = 7 )
    
    # params for lucas kanade optical flow
    lk_params = dict( winSize = (15,15),
                      maxLevel = 2,
                      criteria = (cv.TERM_CRITERIA_EPS | cv.TERM_CRITERIA_COUNT, 10, 0.03))
```

#### Implementing Optical Flow

For the algorith, we must pass an old frame and the next frame. On these frames we must find the points to track. Then the algorithm compares the points on the old frame and the next frame. Every point found has a status number, saved in a vector `st`. If the point on the old frame found on the next frame, the point's status set to 1, otherwise 0. With this `st` vector, we can see which points can we draw. At the end we update the old frame, and the points.

```python
            # find corners on first frame
            old_frame = frame
            old_gray = cv.cvtColor(old_frame, cv.COLOR_BGR2GRAY)
            p0 = cv.goodFeaturesToTrack(old_gray, mask = fgMask, **feature_params)

            # convert frame to gray
            frame_gray = cv.cvtColor(frame, cv.COLOR_BGR2GRAY)

            # ensuring opencv wont crash, calcOpticalFlow only when there are points to track
            if p0 is not None:
                # calculate optical flow
                p1, st, err = cv.calcOpticalFlowPyrLK(old_gray, frame_gray, p0, None, **lk_params)
            
                # Select good points
                if p1 is not None:
                    good_new = p1[st==1]
                    good_old = p0[st==1]

                # draw vectors
                for i,(new,old) in enumerate(zip(good_new, good_old)):
                    a,b = new.ravel()
                    c,d = old.ravel()
                    mask = cv.line(mask, (int(a),int(b)), (int(c),int(d)), color[i].tolist(), 4)
                    frame = cv.circle(frame, (int(a),int(b)), 5, color[i].tolist(), -1)

                # Now update the previous frame and previous points
                old_gray = frame_gray.copy()
                p0 = good_new.reshape(-1,1,2)
```

### `occupation.py`

The purpose of this module, to make sure if theres any major object moving in the frame, for example: animals, humans, bicycles, cars, etc... This way we dont have to appy any contour detecion algorythm, so we can save precious resources. `is_occupied(frame, threshold)` Frame: the input image, this should be a foreground mask. Threshold: with this argument, we can adjust the sensitivity of the detection in range 0 - 10000. the smaller the number, the smaller motion can be detected. 

```python

hist = cv.calcHist([frame], [0], None, [2], [0,256]) # calculating the histogram of the binary image

summa = sum(hist[:,0]) # sum of the pixel intensity

if (hist[1]/summa)*10000 > threshold:
    return True
return False

```

In this code example, we calculate the histogram of the forground mask. And if there is enought white pixels in the mask (this we can adjust with the threshold argument) the function returns True.

## Executing and killing program

I tried using bash scripts to start and stop the program, but its not 100%. So i must research how to do that. Also i could use multithreading in python. There are many possibilities. For now it is the best to start the program manually.  
To do this first we should start the camera module. The & at the end puts the program in the background.  

```
python3 src/src_cam/main.py --input /dev/video0 &
```

With the `jobs -p` command you can list the running processes then with the `kill -9` command it can be stopped.  
For the webservert u can do the same, `python3 web/webserver.py` ...  

The `src/server.py` part of the program can be ran in the foreground.  
Just type `python3 src/server.py` then it starts, to stop it press Ctrl^C.

## Here are some photos about the prototype

![Photo1](![gpio pins](https://github.com/Pecneb/RaspberryPI_MotionDetection/blob/master/IMG_20211221_162110.jpg))
![Photo1](![gpio pins](https://github.com/Pecneb/RaspberryPI_MotionDetection/blob/master/IMG_20211221_162121.jpg))
![Photo1](![gpio pins](https://github.com/Pecneb/RaspberryPI_MotionDetection/blob/master/IMG_20211221_162126.jpg))
![Photo1](![gpio pins](https://github.com/Pecneb/RaspberryPI_MotionDetection/blob/master/IMG_20211221_162133.jpg))