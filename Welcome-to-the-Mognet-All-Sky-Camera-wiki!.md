# What is an All Sky Camera?
An all sky camera is designed to point at the sky and take images at specified periods for capturing cloud cover, cloud types, and to show if the night skies are clear enough for astronomy. 

# What it is Not
It can't really be used as CCTV or a trail cam. There are other Raspberry Pi applications that are more suitable for those roles. Take a look at [MotionEyeOS](https://github.com/ccrisan/motioneyeos/wiki) for a lightweight CCTV application
 
# Why Use This One?
It's simple, basic and cheap. The code is written to be run on a minimal installation, and a Pi Zero copes with it quite happily. The idea is that if it gets accidentally broken, stolen, or suffers a weather related failure then it doesn't cost too much to fix or replace. I think the whole thing can be made for around £60

# Parts Required
Note: I'm in the UK, so these are local links. If you are outside the UK then you may have a more local supplier. Or there's Amazon  
* A Raspberry Pi Zero W (or WH) like this: https://thepihut.com/collections/raspberry-pi/products/raspberry-pi-zero-wh-with-pre-soldered-header
* A Raspberry Pi V2 camera module. It doesn't matter if it has the IR filter or not https://thepihut.com/collections/raspberry-pi-camera/products/raspberry-pi-noir-camera-module
* A suitable wide angle lens e.g. https://thepihut.com/collections/raspberry-pi-camera-lenses/products/m12-lens-180-degree-fisheye-1-2-5-optical-format-1-7mm-focal-length
* A power supply for the Pi
* A suitable memory card. This needs to be a fast transfer one suitable for video or CCTV capture and ideally 16 or 32Gb in size. A 16Gb card holds around ten days worth of captures, a 64Gb holds seven weeks worth!
* A clear CCTV dome and housing

# How to Install
I have tried to make the install as simple as possible

## Installation Instructions

`wget https://github.com/MarkGrimwood/Mognet-All-Sky-Camera-install/archive/refs/heads/main.zip`  
`unzip main.zip`  
`cd Mognet-All-Sky-Camera-install-main/`  
`chmod +x autodeploy`  
`./autodeploy  `

## Alternative Installation Instructions
## Focusing the Camera
I found some [instructions on Medium](https://medium.com/home-wireless/headless-streaming-video-with-the-raspberry-pi-zero-w-and-raspberry-pi-camera-38bef1968e1) that work. Scroll down to the section Install UV4L and WebRTC and work from that short section

# Updating
I've added in some code for updates, as it's likely at some point they'll be needed

## Updating the Code
## Updating GPS Coordinates
In the directory `/home/pi/Mognet-All-Sky-Camera` there is a script called `gpsupdate` that when run will request the new GPS location coordinates, and will recalculate the timings. To update them navigate to the directory, enter `chmod +x gpsupdate` and then `./gpsupdate'. The coordinate entry is the same as in the install.

# How it works
## Back end
## Front end
# Known issues
# The future
# Why Mognet?
I'm a cat magnet. Literally! I also joined [Stargazer's Lounge](https://stargazerslounge.com/) the day I realised that I'd been adopted by another cat
