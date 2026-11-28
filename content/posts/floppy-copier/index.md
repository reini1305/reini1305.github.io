---
title: "Floppy Copier"
date: 2026-11-28T19:21:00+01:00
draft: false # Set 'false' to publish
tableOfContents: false # Enable/disable Table of Contents
description: 'The essential tool for Mavica photographers'
categories:
  - Projects
  - Photography
tags:
  - floppy disk
  - mavica
  - raspberry pi
---

I have a recurring problem when traveling with Mavica cameras (post about them coming soon :tm:) that save images on floppy disks: carrying a massive amount of floppy disks or repeatedly copying images back to other storage media. I do have an USB floppy drive but I don't want to carry a laptop with me necessarily.

## Requirements
My requirements for a tool to copy images/videos off a floppy:
- standalone
- battery-powered
- store images on any USB stick
- no user interaction

I ended up using a Raspberry Pi to copy the images off a USB floppy drive onto another USB mass storage device. The Raspberry Pi interacts with the user using a tiny 128x64 pixel OLED display. The heart of the operation is a single Python script which handles OLED display handling, USB stick mounting and unmounting and file copying. The software is open source and available [here](https://github.com/reini1305/floppy_copier).

## BOM
* Raspberry Pi (3 or higher)
* 128x64 px I2C OLED with SSD1306 driver
* SD card for Raspi OS Lite (min. 8GB)
* USB Stick to hold images
* USB Floppy drive
* optional 3D printed Raspberry Pi [case](https://www.printables.com/model/24942-raspberry-pi-34-b-case) and [lid](https://www.printables.com/model/960375-raspberry-pi-3-oled-display-case-lid)
* optional Powerbank, capable of supplying 5V 3A to run the Raspberry Pi

## Typical Usage

After start, a python script waits until a USB stick is being inserted (detection shown using `USB` text in the first line of the display). It will wait up to 60 seconds for you to connect and insert a Floppy into the USB drive:

![waiting](https://github.com/reini1305/floppy_copier/blob/main/media/copy2.png?raw=True)

It then tries to mount both:

![mounting](https://github.com/reini1305/floppy_copier/blob/main/media/mounting.png?raw=True)

If successfull, all `.JPG` files are copied into a folder of the name `YYYY-MM-DD` on the USB stick: 

![copying](https://github.com/reini1305/floppy_copier/blob/main/media/copy1.png?raw=True)

After unmounting both, it will then wait for you to remove the floppy:

![unmounting](https://github.com/reini1305/floppy_copier/blob/main/media/unmounting.png?raw=True)

![remove](https://github.com/reini1305/floppy_copier/blob/main/media/remove.png?raw=True)

After that, it goes back to waiting for another floppy for 60 seconds and then end (and shutdown the Pi).