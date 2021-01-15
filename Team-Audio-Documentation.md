Team Audio Documentation

Robin Andersson, Belis Sabanovic, Martin Gyllström

- Getting the Respeaker 4-Mic Array up and running on the Raspberry pi 4
The ReSpeaker 4-Mic Array is a quad-microphone expansion board for Raspberry Pi designed for AI and voice applications.
We have used it to build and try out different frameworks and scripts to get the Speaker Diarization and Speaker Recognition for the project.
Here is a quick walkthrough how to get it up and running on the Raspberry pi 4.
First you need to get your Raspberry pi up and running. I used the NOOBS (New OutOfBoxSoftware) operating system for my Raspberry pi. Follow this link to get it up and running[1]. When your OS is working you need to download and install seeed voice card source code and then install all linux kernel drivers.
Use these commands in the terminal:
git clone https://github.com/respeaker/seeed-voicecard
cd seeed-voicecard
sudo ./install.sh
sudo reboot
 If a driver won’t compile with  the latest kernel because of new patches, You might have to use the following command:
sudo ./install.sh --compat-kernel

Check that the sound card name matches the source code seeed-voicecard.

Note this may value alittle between different devices, but should work fine anyway.



Now the ReSpeaker 4 Mic Array should be working and you are able to record sound.

Try to install a program called Audacity to record to see that your ReSpeaker works and is able to record sound and you may listen to the recording with Audacity.
$ sudo apt update
$ sudo apt install audacity
$ audacity // run audacity

If problems occur with playing the recorded sound try following:

My device had problems to play the sound I recorded, I solved it by choosing File-> Export -> Export as MP3.
You can then listen to the Audio-file.



Installing pyAudio
When it comes to pyAudio, there were several errors that needed to be fixed to get the script up and running. The first problem was to install it - it did not work with the pip package at all (pip install pyAudio and sudo pip install pyAudio). After some research, the link below gave some interesting results:

https://raspberrypi.stackexchange.com/questions/84666/problem-on-installing-pyaudio-on-raspberry-pi/84667. 

Basically, the following command was used to install pyAudio on a Raspberry Pi.


$ sudo apt-get install python-pyaudio

Another problem was that the created audio file did not contain any audio (there was no sound in the audio file) when audio was recorded. The code did not throw any error either. After discussions and research, the article below was found, which described how to record on a respeaker with pyAudio.

https://wiki.seeedstudio.com/ReSpeaker_4_Mic_Array_for_Raspberry_Pi/#extract-voice.

The problem was that pyAudio did not catch the right input device. To solve this, a function called get_index.py was used to get the index number of a connected respeker. This index number was later used in pyAudio when audio was recorded:


p = pyaudio.PyAudio()
stream = p.open(
	    …
	    …
	    …
	    input_device_index = ‘index number’
	    )

The function get_index.py was inserted in our class called Recorder. It will run before pyAudio records, since pyAudio needs a variable input_device_index (illustrated above), which it gets from get_index.py.


Our code is available on github: https://github.com/belismau/audio-recorder.

Script to record audio on respeaker

To record an audio file (.wav) and save it with Python, pyAudio and keyboard has been used. PyAudio makes it possible to record audios with Python, and keyboard library is used to detect keyboard inputs from a user.

pyAudio:     https://people.csail.mit.edu/hubert/pyaudio/docs/ 
keyboard:   https://www.geeksforgeeks.org/keyboard-module-in-python/

This script has been created to work on Raspberry Pi with a ReSpeaker, but running it on a Mac or Windows computer should also work.

Installing keyboard
There were no errors when keyboard was installed with the following command:

$ sudo pip install keyboard


However, all packages and libraries related to this script needed to be installed with sudo command (admin privileges) since running a script containing keyboard library requires it. This was discovered when everything was installed and the app was running with the command 

$ python app.py


It throwed following error:


OSError: Error 13 - Must be run as administrator

To fix the error, following command was used:

$ sudo python app.py

Quick install guide for the Script using the terminal
Installation
$ git clone https://github.com/belismau/audio-recorder
$ cd audio-recorder
$ sudo pip install keyboard
$ sudo apt-get install python-pyaudio
Run
$ sudo python app.py


