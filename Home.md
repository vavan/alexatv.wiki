# Alexa, control my TV. The right way.

## Intro, or why should I read this?

You bought Echo device to hear all Alexa jokes and songs. I can't agree more that it is cute and adorable, but what if you want to do real use out of it. Like control some device with your voice. There is one good candidate for that - your TV. You most certainly have such kind of device, and Alexa knows how to handle it. There are two option to do that - "buy" or "build". For "buy" option you can go with Logitech Harmony Hub or similar device. But I strongly believe you are here for option two - to build it. Fear not my fellow reader - I'll walk you through rough sea of embedded engineering and mouse clicking, and we are going to do it the right way.

## Why the right way is better?

There are many instructions bouncing around internet of how to do voice control using Alexa. Usually they follow the simplest possible way to do the job. And, again, usually they pay zero attention to security, stability and reliability. The worse thing is how voice commands should be said - you have to ask Alexa to ask someone else to do the job - "Alexa, ask Raspberry to volume up TV". If all of that would not be enough you have to explicitly specify all the possible form of the sentence you may say. We are going to avoid all of that and use Smart Home Skills - the skills Alexa developers were so nice to create specially for us. 

The result you may achieve if you follow me to the end is control your TV with simple and natural utterances (voice commands). Also the setup is going to be secure and reliable enough to throw your old TV remote away for good.

There are couple steps that need to be done to achieve our goal:
 - setup Alexa Smart Home Skill
 - create AWS Lambda to get your Alexa requests
 - setup IoT broker, to publish your request
 - build a hardware piece - pretty simple IR blaster on Raspberry Pi
 - run MQTT service on Raspberry to receive your published requests and turn them into IR commands

Sounds complicated? Not a bit!


#Step 1. Smart Home Skill & Lambda

Couple words about what is a skill and what for you need Lambda. You can think about a skill as voice-era application. And as a mobile app uses touch for input and display for output, a skill uses voice command for input and Lambda for output. Lambda defines how exactly your skill reaction would look like. 

Enough talking, lets do clicking. For the first step just go through the tutorial
 https://developer.amazon.com/docs/smarthome/steps-to-build-a-smart-home-skill.html.

 - https://developer.amazon.com/docs/smarthome/steps-to-build-a-smart-home-skill.html#register-as-an-amazon-developer-and-create-the-skill
 - https://developer.amazon.com/docs/smarthome/steps-to-build-a-smart-home-skill.html#add-a-lambda-function
 - https://developer.amazon.com/docs/smarthome/steps-to-build-a-smart-home-skill.html#create-an-iam-role-for-lambda
 - https://developer.amazon.com/docs/smarthome/steps-to-build-a-smart-home-skill.html#create-a-lambda-function
And this is where you need to slow down. In the last two steps choose Python 2.7 instead of Node.js and take Lambda code from here.
https://developer.amazon.com/docs/smarthome/steps-to-build-a-smart-home-skill.html#provide-account-linking-information
 do this section and make sure your Lambda is working. Account linkind, discovery
The secure connection between your Echo device, your skill and your Lambda is achieved by linking accounts. 
 
Than go forward to https://developer.amazon.com/docs/smarthome/steps-to-build-a-smart-home-skill.html#test-your-skill

Test it
The Lambda is just a function that is called by Alexa service for each request. All the communication starts with Discovery request. Response on Discovery defines what interfaces your device supports. The Lambda you've just created supports three Alexa interfaces - Power, Input and Step Speaker. Power interface is to turn a TV on and off, Input - to switch from HDMI1 to HDMI2 and StepSpeaker - to change volume. Why did I choose Step Speaker over Speaker? Because Speaker is to set an absolute value ("set the volume to 10"), Step Speaker for relative ("volume TV up by 10"). My TV, as well as most of them, has only volume up and volume down buttons on remote. So StepSpeaker it is.

Lambda also defines the name of your device - the name you need to use to identify which of your devices you are talking to. The name you gave to your device is TV (friendlyName field in handle_discovery). After completed discovery you may try the voice command and check the logs for results. Try some of the following:
 - "Alexa, turn TV off"
 - "Alexa, turn on TV"
 - "Alexa, volume TV up"
 - "Alexa, volume up TV by 20"
 - "Alexa, change TV input to XBOX"
 - "Alexa, change TV to Cable"
 - "Alexa, mute TV"

One last thing, in case you are the chosen one - only chosen ones may dare to change the code. So if you do you may notice that in Speaker Interface discovery response properties are written as "joined" JSON nodes ("properties.supported"). Don't try to fix this - you Speaker skills wouldn't work if you do. This is a bug on Amazon side. https://stackoverflow.com/questions/45182599/smart-home-device-implementing-alexa-speaker-interface-not-responding-to-volume

You should see errors in the log like "can't publish to IoT". Don't be afraid, we are going to fix this in the next step.

# Step #2 IoT Broker

This step is even simpler. Follow the clicks - http://docs.aws.amazon.com/iot/latest/developerguide/iot-sdk-setup.html
As a result you need to download authority certificate (can be taken here), your certificate and private key <where to get them>. 

Now you need to allow your Lambda to talk to publish requests on your topic. https://forums.aws.amazon.com/thread.jspa?threadID=224538

Test it
Open you IoT page again. The topic your Lambda is publishing is sdk/python/tv <TODO: to global const, change it>. Type the topic name into <TBD>. Now try to say some of the command to Alexa. You should see the requests published on the page almost instantly.

Congratulations, the cloud part is done. Follow me to the dungeons of embedded world!

# Step #3 Your Raspberry

It is super easy to set up a Raspberry board. You can Google it in 10 sec. Once you get to a console 

# Step #1 Hardware part

Essentially, you need to build IR blaster. From hardware perspective it means connect IR LED to Raspberry PI. With 10-20cm wires you can hook the LED to the front of your TV and hide Raspberry behind it. It might look pretty neat, actually. As LED is very close to the TV we don't need amplifier for it. You may have seen some schematics for transmitter also - forget about it, it's not needed here. 

Hardware you need to get:
- IR transmitter (IR LED). https://www.amazon.com/AIRSUNNY-three-Infrared-Emission-Receiver/dp/B00EFOQEUM
- Resistor. Whatever you may find around. Anywhere between 10kOhm and 100kOhm is ok. 
- Two wires to connect the thing to the Raspberry GPIO

There is an alternative for people with fear of soldering:
 - IR shield: https://www.amazon.com/Digital-Receiver-Transmitter-Arduino-Compatible/dp/B01E20VQD8/ref=pd_sim_60_3?_encoding=UTF8&psc=1&refRID=8DFEPHCX260TMWGTN93C

Connect one LED pin to the Raspberry GPIO 22, another one through the resistor to ground. Nothing gonna blow up if you mess up with pins and GPIOs. You are about to test the setup in a sec. Just remember the resistor - if you connect LED directly it is most certainly going to die.

Done with hardware, lets go to the exciting world of embedded software. 

# Step #2. Control your TV from Raspberry command line

Open ssh to your Raspberry and shoot:

sudo apt-get install lirc
sudo sh -c 'echo lirc_dev >> /etc/modules'
sudo sh -c 'echo "lirc_rpi gpio_out_pin=22" >> /etc/modules'
sudo sh -c 'echo "dtoverlay=lirc-rpi,gpio_out_pin=22" >> /boot/config.txt

Get hardware.conf and copy it to /etc/lirc/hardware.conf
Find your remote config file and save it as /etc/lirc/lircd.conf. You can look here - https://sourceforge.net/p/lirc-remotes/code/ci/master/tree/remotes/. Or google for "lirc <your remote part number>". 

Reboot your Raspberry.

Test it. 
Take a look at your /etc/lirc/lircd.conf. There is a 'name' field at beginning of it. For mine it is CT-90325. Once you know your remote name and looked for couple key codes in the same file, shoot something like:

irsend SEND_ONCE CT-90325 KEY_VOLUMEUP

If your TV volume did not go up:
- do irsend in a endless cycle and look at LED through your phone camera, you should see LED blinking
- if it is not blibking - make sure LED is connected to 22nd GPIO and Ground
- try to swap LED pins

Here is more detailed article about IR transmitter and receiver.





