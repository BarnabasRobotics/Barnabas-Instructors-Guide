---
layout: lesson
title: Lesson 6 &middot; Getting Started With Coding
suggested_time: 30 minutes
videos:
    - link: https://youtu.be/E1CUYUmXCFc
      text: Getting Started With Coding
---





## Project Overview

I show you how to upload code to your WIFI Wheeler and modify your car to go backwards and forwards.  



## Materials

Need materials?  [Purchase the WIFI Wheeler kit at our e-store](https://shop.barnabasrobotics.com/products/barnabas-wifi-wheeler-wifi-enabled-2wd-dc-motor-car-kit-ages-11?_pos=1&_psq=wifi+wheeler&_ss=e&_v=1.0).  

Classroom sets available.  Contact us at info@barnabasrobotics.com to inquire. 



## Tutorial Video

Source code: [https://github.com/BarnabasRobotics/WIFI-Wheeler/blob/main/wifi_wheeler.ino](https://github.com/BarnabasRobotics/WIFI-Wheeler/blob/main/wifi_wheeler.ino)

Coding Site: [https://code.barnabasrobotics.com/](https://code.barnabasrobotics.com/ ) 

{% include youtube.html id='E1CUYUmXCFc' %}

#### Troubleshooting

Having issues uploading?  See tips below for common issues.

**Windows**

- If the weMos controller device shows up as "**USB2.0-Ser!**" in the select port box, sometimes you will get a "Failed to execute 'open' on 'SerialPort'" error.  To fix this, download the version 3.7.2022.01 driver and install it. https://support.arduino.cc/hc/en-us/articles/13148652511260-avrdude-ser-open-can-t-set-com-state-for-COMn?utm_source=chatgpt.com

  <img src="ch341_ser.png" alt="fig-01_1" style="zoom:60%;" class="image left" />

<img src="ch341_error.png" alt="fig-01_1" style="zoom:100%;" class="image left" />

**Mac**

- Sometimes the weMos controller will show up as **two different USB2.0 devices** in the port selection window.  Make sure to try uploading to both options.  One of them will work!

<img src="mac_ch341.png" alt="fig-01_1" style="zoom:100%;" class="image left" />

