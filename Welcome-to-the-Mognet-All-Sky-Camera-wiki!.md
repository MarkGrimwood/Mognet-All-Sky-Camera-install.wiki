# What is an All Sky Camera?
An all sky camera is designed to point at the sky and take images at specified periods for capturing cloud cover, cloud types, and to show if the night skies are clear enough for astronomy. 

# What it is Not
It can't really be used as CCTV or a trail cam. There are other Raspberry Pi applications that are more suitable for those roles. Take a look at [MotionEyeOS](https://github.com/ccrisan/motioneyeos/wiki) for a lightweight CCTV application
 
# Why Use This One?
It's simple, basic and cheap. The code has been written to be run on a minimal installation, and a Pi Zero copes with it quite happily, as does an old model B. The idea is that if it gets accidentally broken, stolen, or suffers a weather related failure then it doesn't cost too much to fix or replace. I think the whole thing can be made for around £60

# Parts Required
Note: I'm in the UK, so these are local links. If you are outside the UK then you may have a more local supplier. Or there's Amazon  
* A Raspberry Pi Zero W (or WH) like this: https://thepihut.com/collections/raspberry-pi/products/raspberry-pi-zero-wh-with-pre-soldered-header It doesn't have to be the Zero specifically as any model Pi should work, with the exception of the Pico and Compute modules
* A Raspberry Pi V2 camera module. It doesn't matter if it has the IR filter or not https://thepihut.com/collections/raspberry-pi-camera/products/raspberry-pi-noir-camera-module The earlier models and some of the alternatives will also work but they won't be as sensitive. As long as the camera can be driven by raspistill it will work. Webcams are not generally suitable as they need to be called by fswebcam instead.
* A suitable wide angle lens e.g. https://thepihut.com/collections/raspberry-pi-camera-lenses/products/m12-lens-180-degree-fisheye-1-2-5-optical-format-1-7mm-focal-length
* A power supply for the Pi
* A suitable memory card. This needs to be a fast transfer one suitable for video or CCTV capture and ideally 16 or 32Gb in size. A 16Gb card holds around ten days worth of captures, a 64Gb holds seven weeks worth!
* A clear CCTV dome and housing

# How to Install
Follow the standard setup instructions to install the latest version of Raspbian on your memory card, and set it up for wifi and ssh. A quick internet search will find instructions for your particular model of RPi.  

I have tried to make the install as simple as possible. The install script will even do the bug fix and security updates for the Pi. If you want you can still do that step manually using `sudo apt-get update` and then `sudo apt-get upgrade`

## Installation Instructions
I have been testing any running mine headless (i.e. remote access via command line) to install and modify. For installation this way, ssh onto the Pi and use the following commands for set up:  
`wget https://github.com/MarkGrimwood/Mognet-All-Sky-Camera-install/archive/refs/heads/main.zip`  
`unzip main.zip`  
`cd Mognet-All-Sky-Camera-install-main/`  
`chmod +x autodeploy`  
`./autodeploy  `

## Alternative Installation Instructions
Sometimes the above installation instructions fail. On one occasion ffmpeg failed to install for no obvious reason, so I just run the autodeploy script again and it installed second time with no problem  

One early user couldn't unzip the downloaded file using the unzip command, so they downloaded it onto a PC, unzipped it there, and then transferred it via a memory stick  

If you are running the GUI version of Rasbian, then it is ok to download, extract, and execute the code that way. Just remember to execute it in the terminal so that the setup questions can be answered

## Focusing the Camera
I found some [instructions on Medium](https://medium.com/home-wireless/headless-streaming-video-with-the-raspberry-pi-zero-w-and-raspberry-pi-camera-38bef1968e1) that work. Scroll down to the section Install UV4L and WebRTC and work from that short section

# Updating
I've added in some code for updates, as it's likely at some point they'll be needed

## Updating the Code
Performing a code update is similar to an install. The code is downloaded as before, but a different script is run. This time it's `update` instead of `install`. The update script will overwrite the back end and front end code leaving the current and captured images intact  
`wget https://github.com/MarkGrimwood/Mognet-All-Sky-Camera-install/archive/refs/heads/main.zip`  
`unzip main.zip`  
`cd Mognet-All-Sky-Camera-install-main/`  
`chmod +x update`  
`./update`  

## Updating GPS Coordinates
In the directory `/home/pi/Mognet-All-Sky-Camera` there is a script called `gpsupdate` that when run will request the new GPS location coordinates, and will recalculate the timings. To update them navigate to the directory, enter `chmod +x gpsupdate` and then `./gpsupdate`. The coordinate entry is the same as in the install.

# How it works
The code has been created to capture an image once per minute during the day and once every two minutes at night. It takes longer to capture an image at night, not just because a ten second exposure is needed to capture low luminance objects, but because raspistill seems to need a lot of extra time. The image capture timing is driven from a cron job that is set up in `mgasc.sh`. This cron job is also set to trigger the `dailyupdate.sh` script every day at noon.    

## Back end
TODO  

### mgasc.sh
TODO  

### dailyupdate.sh
TODO  

### capture.sh
TODO  

### movie.sh
TODO  

## Front end
TODO  

# Known issues
There are a few known issues. Some of these will hopefully be fixed in the next version
* Sometimes the live display gets corrupted. This only seems to affect the live display and doesn't appear on the saved images or videos. I suspect it's a timing thing when adding text to the image in some PHP code
* Downloading the current video sometimes gets interrupted. This is due to the back end code overwriting the video file while it's still in use. I'm sure it's fixable but I don't yet know how exactly (I assume that the OS or lighttpd can report that the file is in use even if set to read only, and then I could create something to overwrite when free)

# The future
There are always improvements that could be made and defects to be fixed. I have few planned  
* Air temperature sensor code. Pete's original version had that as an option and I didn't get round to buying the necessary sensor, so I disabled the code for now. 
* Revisit the timing setup script. I don't know how well it will work for locations close to the polar circles towards midsummer and midwinter, and for inside the polar circles at those times I haven't written anything yet. I think there may be a better way to do it than what I've done for this version
* Fix the historic image navigation. At the moment it's not possible to see if it's fetching the next picture or not
* Fix the image list display so that it only recall the thumbnails for the areas of screen seen and not attempt the whole lot at once

# Why Mognet?
I'm a cat magnet. Literally! I also joined [Stargazer's Lounge](https://stargazerslounge.com/) the day I realised that I'd been adopted by another cat
