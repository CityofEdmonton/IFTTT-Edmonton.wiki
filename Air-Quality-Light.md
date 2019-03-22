# Edmonton Air Quality Light
Edmonton used our IFTTT trigger to create a beautiful and informative light installation by local artist Dylan Toymaker. Follow this guide to learn how we did it.

<img src="https://i.imgur.com/cqT8WL4.jpg" />

## Guide

### Requirements

 * 3x LIFX smart bulbs (we use [this](https://www.lifx.com/products/lifx-e26?variant=13619045957706) one)
 * a light fixture to plug the bulbs into
 * a LIFX account (sign in [here](https://cloud.lifx.com/sign_in))
 * the LIFX mobile app (either Android or iOS)

### 1. Sync your bulbs to your LIFX mobile app

Follow the interactive guide [here](http://www.lifx.com/setup) to get set up.

At this point, you should be able to control the colors of your bulbs from your mobile device. Now to get IFTTT controlling them!

### 2. Connect IFTTT to your LIFX account

<img src="https://i.imgur.com/OudkPSA.png" height="300" />

Find the City of Edmonton's Albertan air quality applet. Click to turn it on. It will prompt you to connect to the LIFX account that you synced your LIFX bulbs to in the previous step. 

<img src="https://i.imgur.com/JEUjsi8.png" height="150" />

Log into LIFX with your previously created account.

### 3. Configure the IFTTT applet

Select the city you want to monitor the air quality for.

<img src="https://i.imgur.com/IMjYb3T.png" />

*** IMPORTANT ***
If you want to change the color of your LIFX bulb, you must set the _Color_ field to _Custom, see Advanced_. This allows our IFTTT trigger to override the bulbs color.

<img src="https://i.imgur.com/K2vIYgt.png" />

Ensure you've selected the right smart LIFX bulb in the _Which Lights?_ section and you should be good to go! Note that it may take up to a couple of hours to start receiving updates.