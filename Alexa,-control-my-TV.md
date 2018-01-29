# Intro, or why should I read this?

You bought Echo device to hear all Alexa jokes and songs. I can't agree more that it is cute and adorable, but what if you want to do real use out of it. Like control some device with your voice. There is one good candidate for that - your TV. You most certainly have such kind of device, and Alexa knows how to handle it. There are two option to do that - "buy" or "build". For "buy" option you can go with Logitech Harmony Hub or similar device. But I strongly believe you are here for option two - to build it. Fear not my fellow reader - I'll walk you through rough sea of embedded engineering and mouse clicking, and we are going to do it the right way.

# Why the right way is better?

There are many instructions bouncing around internet of how to do voice control using Alexa. Usually they follow the simplest possible way to do the job. And, again, usually they pay zero attention to security, stability and reliability. The worse thing is how voice commands should be said - you have to ask Alexa to ask someone else to do the job - "Alexa, ask Raspberry to volume up TV". If all of that would not be enough you have to explicitly specify all the possible form of the sentence you may say. We are going to avoid all of that and use Smart Home Skills - the skills Alexa developers were so nice to create specially for us. 

The result you may achieve if you follow me to the end is control your TV with simple and natural utterances (voice commands). Also the setup is going to be secure and reliable enough to throw your old TV remote away for good.

There are couple steps that need to be done to achieve our goal:
 - Setup Alexa Smart Home Skill
 - Create AWS Lambda to get your Alexa requests
 - Setup IoT broker, to publish your request
 - Run MQTT service on Raspberry to receive your published requests and translate them into IR commands
 - Extend your Raspberry Pi with IR blaster

Sounds complicated? Not a bit!


# Step 1. Smart Home Skill & Lambda

### Do it

Do you know what is a skill and what for you need Lambda? It is simple, let me explain it using mobile app analogy. Mobile app uses touch for input and display for output. A skill uses voice command for input and Lambda for output. Lambda also defines how exactly your skill reaction would look like, or rather sounds like. 

The Lambda is just a function that lives in AWS cloud and it is called by Alexa service for each request. The communication between Alexa and Lambda starts with Discovery request. Response to this request defines what interfaces your device supports. 

Code for your Lambda function is [here](TODO). It supports three Alexa interfaces - Power, Input and Step Speaker. The name of your about to appear deice is "TV". If you wish to change it - look for `friendlyName` field in `handle_discovery` function and change it. Other fields, like `manufacturer` are pretty much meaningless.  

Enough talking, lets do clicking. To create a skill you need to go through [steps to build a smart home skill](https://developer.amazon.com/docs/smarthome/steps-to-build-a-smart-home-skill.html). Lets go together:

 - _Register amazon developer and create a new skill_.
 - _Create Lambda function_.
   - _Create an IAM Role for Lambda_.
   - _Create a Lambda function and add code_. Here you need to slow down a little. In the step 8 specify Python 2.7 as runtime, and in step 10 copy Lambda code from [TODO](https://github.com/vavan/raspi_remote/wiki).
 - _Finish configuring and test the Lambda function_. Just make sure your Lambda doesn't return errors.
 - _Configure ARNs_
 - _Provide Account Linking Information_. Here is another article that covers account linking much better - [TODO](todo)
 - _Test Your Skill_. And here we are going to test it

> Side note for the chosen ones - the ones dare to change the code. You may notice that in Speaker Interface discovery response properties are written as "joined" JSON nodes - "properties.supported". Don't try to fix this - you Speaker skills wouldn't work if you do. This is a [bug on Amazon side](https://stackoverflow.com/questions/45182599/smart-home-device-implementing-alexa-speaker-interface-not-responding-to-volume). 
> Finally you may find more info about Alexa interfaces on this page - [Alexa Skills Kit](https://developer.amazon.com/docs/device-apis/message-guide.html).

### Test it

After completed discovery try asking Alexa some of the following commands. Check logs for  correct responses. Exact content of each request and response you may find on [list of all messages on git](https://github.com/alexa/alexa-smarthome/tree/master/sample_messages). You may see errors in the log like "can't publish to IoT". Don't be afraid, we are going to fix this in the next step.
 - "Alexa, turn TV off"
 - "Alexa, turn on TV"
 - "Alexa, volume TV up"
 - "Alexa, volume up TV by 20"
 - "Alexa, change TV input to XBOX"
 - "Alexa, change TV to Cable"
 - "Alexa, mute TV"

# Step #2. IoT Broker

### Do it

This step is even simpler. Follow the clicks - [IoT SDK Setup](http://docs.aws.amazon.com/iot/latest/developerguide/iot-sdk-setup.html). The result of this is the MQTT broker in AWS cloud and three files that you need to download and place on Raspberry in the next step. Three files are authority certificate (can be taken [here](TODO)), your certificate and private key [where to get them](TODO). 

Now you need to allow your Lambda to talk to publish requests on your topic. https://forums.aws.amazon.com/thread.jspa?threadID=224538

### Test it

Open you IoT page again. The topic your Lambda is publishing is sdk/python/tv <TODO: to global const, change it>. Type the topic name into <TBD>. Now try to say some of the commands to Alexa. You should see the requests published on the page almost instantly. Also if you check your Lambda log messages the error should be gone.

Congratulations, the cloud part is done. Follow me to the dungeons of embedded world!

# Step #3. Raspberry, IoT subscriber

### Do it

I assume you know how to setup Raspberry. If you don't [here](https://www.raspberrypi.org/help/quick-start-guide/) is where to start. 

Once you have Raspberry ready, install Amazon IoT Python SDK on it `pip install AWSIoTPythonSDK` and download python IoT service from [this git](TODO). The service is a subscriber for the same MQTT topic you have made on previous step. Any command that Alexa would post on the topic would be received by Raspberry. 

> Again, the chosen one may say, "ok with Lambda, but why do we need MQTT? Why Alexa is not sending messages directly to raspberry". It could. But this would mean Raspberry should be accessible from the cloud, you would have to open DMZ or Port Forwarding in your home NAT. Essentially exposing your poor Raspberry to all the hackers in the world. Also if you are interested in more details about IoT SDK [start here](https://github.com/aws/aws-iot-device-sdk-python).

### Test it

On the Raspberry, where you downloaded the code, do: 

`python alexa_iot_service.py --debug`

After than ask Alexa some of the commands. You should see meaningful messages in the console. 

# Step 4. Hardcore or IR blaster

### Do it

The task is to connect IR LED to Raspberry Pi. With 20cm wires you can hook the LED to the front of your TV and hide Raspberry behind it. Looks pretty neat actually. As LED is very close to the TV we don't need amplifier for it. 

Hardware you need to get:
- IR transmitter [IR LED](https://www.amazon.com/AIRSUNNY-three-Infrared-Emission-Receiver/dp/B00EFOQEUM)
- Resistor. Whatever you may find around. Anywhere between 10kOhm and 100kOhm is ok. 
- Two wires to connect the thing to the Raspberry GPIO

There is an alternative for people with fear of soldering - [sort of IR shield](https://www.amazon.com/Digital-Receiver-Transmitter-Arduino-Compatible/dp/B01E20VQD8/ref=pd_sim_60_3?_encoding=UTF8&psc=1&refRID=8DFEPHCX260TMWGTN93C)

Connect one LED pin to the Raspberry GPIO 22, another one to the resistor and then to the Ground. Nothing gonna blow up if you mess up with pins and GPIOs. You are about to test the setup in a sec. Just remember the resistor - if you connect LED directly it is most certainly going to die. [Here is where you can find exact locations of your pins](https://i.stack.imgur.com/sVvsB.jpg) - GPIO 22 (pin 15) and Ground (anyone is ok, like pin 14).

Done with hardware, lets go to the exciting world of embedded software. 

# Step #4. Control your TV from Raspberry command line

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




