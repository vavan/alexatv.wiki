# Alexa, control my TV. The right way.

There are many instructions out there about how to do voice control using Alexa. Usually it goes the simplest possible way. Obviously ignoring security, stability, reliability and usability. So what if you really want to control your TV with Alexa? Not just once to show off, but to be able to throw your old school IR remote away for good.

If you interested - follow me here, fill how it is to be a real engineer! 

# Step #1 Hardware part

Essentially, we need to build IR blaster. From hardware perspective it means connect IR LED to Raspberry PI GPIOs. If you use 10-15cm wires you can hook the LED to a front of your TV and hide Raspberry behind TV. It might look pretty neat, actually. As LED is very close to the TV we don't need amplifier for it. Also there is no any interest for us in IR receiver part. 

Hardware required for super cheap and tiny option:
- IR transmitter (IR LED). https://www.amazon.com/AIRSUNNY-three-Infrared-Emission-Receiver/dp/B00EFOQEUM
- Resistor. Whatever you may find around. Anywhere between 10kOhm and 100kOhm is ok. 
- Two wires to connect the thing to the Raspberry GPIOs

Little bigger option, for people with fear of soldering:
 - IR shield: https://www.amazon.com/Digital-Receiver-Transmitter-Arduino-Compatible/dp/B01E20VQD8/ref=pd_sim_60_3?_encoding=UTF8&psc=1&refRID=8DFEPHCX260TMWGTN93C

Connect one LED pin to the Raspberry GPIO 22, another one through the resistor to ground. Nothing gonna blow up if you messed up with pins and GPIOs. We are about to test the setup in a sec. Just remember the resistor - if you connect LED directly it most certainly is going to die.

Done with hardware, lets go to the exciting world of embedded software. 

# Step #2. Control your TV from Raspberry command line

Open ssh to your Raspberry and shoot:

sudo apt-get install lirc
sudo sh -c 'echo lirc_dev >> /etc/modules'
sudo sh -c 'echo "lirc_rpi gpio_out_pin=22" >> /etc/modules'
sudo sh -c 'echo "dtoverlay=lirc-rpi,gpio_out_pin=22" >> /boot/config.txt

Get hardware.conf and copy it to /etc/lirc/hardware.conf
Find your remote config file and place it as /etc/lirc/lircd.conf. I found mine here - https://sourceforge.net/p/lirc-remotes/code/ci/master/tree/remotes/

Reboot your Raspberry.

Test it. 
Take a look as your /etc/lirc/lircd.conf. There is a name field at the very beginning of it. For mine it is CT-90325. Once you know your remote name and looked for couple key codes, shoot something like:

irsend SEND_ONCE CT-90325 KEY_VOLUMEUP

If your TV volume did not go up 
- do irsend in a endless cycle and look at LED through your phone camera, you should see LED blinking
- if it is not - make sure it is connected to 22nd GPIO and Ground
- try to swap LED pins

#Step 3. 

