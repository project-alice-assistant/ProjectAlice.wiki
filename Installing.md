### WARNING --- This is an alpha release! It is subject to major changes and the target audience is people with some knowledge of their devices, coding and basic stuff! ---

There are for now 2 install methods and the fastest is the image download + flashing. The other one is a manual download and install.

### The Flashing method
- Download our prefabricated Raspbian stretch image:
   - [Direct download](https://projectalice.ch/ProjectAliceImages/ProjectAlice-MainUnit-Stretch-shrunk-alpha2.zip)
      - Hosted in Switzerland, not mirrored. For non Europe, try our torrent, hosted in USA
   - [Magnet link](magnet:?xt=urn:btih:b3cb46d17be64938b9a14224ce807037917521a7&dn=ProjectAlice-MainUnit-Stretch-shrunk-alpha2.zip&tr=udp%3a%2f%2ftracker.openbittorrent.com%3a80)
   - [Download torrent](https://torrent.projectalice.ch/ProjectAlice-MainUnit-Stretch-shrunk-alpha2.zip.torrent)
   - MD5 Checksum: `079D9538BB053F0AC06006B9D8A82F57 | 3'301'394'931 octets`
 - This image has nothing more than Python 3.7 pre installed along with Project Alice and its dependencies
 - User is "pi" and password is "umbrella"
 - If you wonder what's installed: [Wiki](https://github.com/project-alice-powered-by-snips/ProjectAlice/wiki/What's-pre-installed)
- Flash the image to your SD card
- **do not place any wpa_supplicant.conf or ssh file in boot**
- Create a file on /boot, name it "ProjectAlice.yaml"
- Paste the following content:

```yaml
---
################################################
#                                              #
#       Project Alice quick install file       #
#                                              #
# Edit the content of  this file to your needs #
# and   place   it in  /boot/ProjectAlice.yaml #
# after   flashing  your  sd  card   with  our #
# Project Alice image.                         #
#                                              #
# Upon  first  boot  Alice  will perform  some #
# updates and configure according to this file #
#                                              #
################################################
#            DON'T CHANGE ME                   #
version: 1.03
################################################

# If you place this file into /boot after a first initialization it won't overwrite your settings unless you set this to yes
forceRewrite: no

# By setting the next paramater to yes, ProjectAlice will also install all the required dependencies
doGroundInstall: yes

# Base configs
wifiNetworkName:
wifiWPAPass:
wifiCountryCode:

deviceName: default
soundPlaybackAndRecordEnabled: yes


# Connection
mqttHost: localhost
mqttPort: 1883

# Required to generate/train and download the assistant. We strongly suggest a new account
snipsConsoleLogin:
snipsConsolePassword:

# Leave empty if this is the first time you use ProjectAlice
snipsProjectId:

# Your Snips registered nickname
intentsOwner:

# hardware - Turn only one to yes!
audioHardware:
    usbMic:             no
    respeaker2:         no
    respeaker4:         no
    respeaker6MicArray: no
    respeaker7:         no
    respeakerCoreV2:    no
    googleAIY:          no
    googleAIY2:         no
    matrixCreator:      no
    matrixVoice:        no

# Capture
micSampleRate: 44100
micChannels: 1

# System
# Whether to install Snips Led Control or not. SLC is the best way to manage your device leds if you have any
useSLC: yes
stayCompletlyOffline: no
keepASROffline: yes
keepTTSOffline: yes
moduleAutoUpdate: yes
webInterfaceActive: yes

# You should leave this by default, but who knows
newDeviceBroadcastPort: 12354

# Project Alice
# 'en', 'fr' or 'de'. For more, we seek helpers ;-)
activeLanguage: en

# The language country code
activeCountryCode: US

baseCurrency: CHF

# Either 'metric', 'kelvin' or 'imperial'
baseUnits: metric

# Telemetry data, such as temperature, pressure, humidity and others depending on your sensors can be kept in your internal database for forecast or AI use
enableDataStoring: yes

# Set to max entries to keep, 0 to disable pruning
autoPruneStoredData: 1000

# If an intent returns less confidence score than this it will be considered as not understood
probabilityTreshold: 0.5

# If set to yes Alice will only answer with shorter answers, when available
shortReplies: no

# If set to yes Alice will whisper instead of using short answers when you are sleeping. Currently only available with Amazon TTS
whisperWhenSleeping: no

# Either 'snips' or 'google'
asr: snips

# Either 'pico', 'snips', 'mycroft', 'amazon' or 'google'
tts: pico

ttsType: female
ttsVoice: Joanna
ttsLanguage: en-US

# Amazon Polly
# https://docs.aws.amazon.com/en_us/general/latest/gr/rande.html
awsRegion: eu-central-1
awsAccessKey:
awsSecretKey:

# Github - Github limits the api calls to 60 per hour unless you create a token (free) for your account
# Github is used to keep your modules up to date and install new ones as well as updating Project Alice
# This is not mendatory but strongly recommanded https://help.github.com/en/articles/creating-a-personal-access-token-for-the-command-line
githubUsername:
githubToken:

# !WARNING! You know what you are doing by changing the following to anything else than "master"!
# This allows to init ProjectAlice on any branches, even unstable ones
updateChannel: master

# Google
# If you are using Google as ASR and/or TTS you need to create an account on their console and activate the API
# for speech recognition and/or text to speech. Once activated, choose to create a service account and paste the
# content of the file here
googleServiceFile: {}

...
```

- Configure it according to your informations and needs
- Save it, unplug your sd, plug it in your raspberry pi and power up your raspberry.
- Alice should boot by herself and connect to your wifi, update, configure and start. This may take a while, so do not unplug until she has spoken to you! We haven't yet made a monitoring tool for advancement, but if it goes beyond 10 minutes, you may want to ssh to your raspberry and check what's going on in the Alice logs `tail -n 250 /home/pi/ProjectAlice/var/logs/logs.log`

**Pro-tip:** Just before powering up your raspberry, go to your router interface, usually on 192.168.1.1 (or 192.168.0.1) and check your wifi connected devices. You should see your raspberry connecting with the host name "ProjectAlice". Get the ip and ssh to your raspberry. Not that due to several reboots, it might fail if you try to connect while it is rebooting. Once connected, check what's going on by typing `tail -f ProjectAlice/var/logs/logs.log`

------------------


### The Installer method

This method has been long used but still requires some fixing and fiddling. It takes much more time especially because it needs to compile python 3.7.

- Flash your sd card with latest raspbian stretch lite. You don't need the desktop! Buster is not yet supported but shall soon
- Setup the ssh and the wifi connection: https://www.raspberrypi.org/forums/viewtopic.php?t=191252
- Plug your microphone and speakers. If you do use devices such as respeakers, matrix or others, they are supported
- SSH to your device. For windows users, I do recommend Kitty, a Putty brother with auto reconnection and login: http://www.9bis.net/kitty/?page=Download
- Setup your raspberry: `sudo raspi-config`: Change the password, set your timezone, expand your main partition, enable SPI and I2C, force the audio on 3.5mm jack if needed.
- Install git: `sudo aptitude install -y git`
- Git clone the installer to /home/pi `https://github.com/project-alice-powered-by-snips/ProjectAliceInstaller`
- run install.sh
(- Get the latest Project Alice installer: `wget modules.projectalice.ch/Installer -O ~/painstaller.sh
- Make it executable: `sudo chmod +x painstaller.sh`
- Run it! `sudo ./painstaller.sh`)

The installer will guide you through the install process. Note that for now, the installer only support main unit installing and we are working on a better, more polished experience. Installing will take time! We are installing many different things and especially Python 3.7. You do not need to optimize it when the question comes! For the time being, do no install snips-google-asr as it is deprecated by Snips and will most likely be removed. We are working on oour own solution.

While the installer is working, take a tour to [https://console.snips.ai](https://console.snips.ai), create yourself an (new) account. Keep the login, password and username in mind, Alice needs to know them! If you intend to use Google Wavenet or Amazon Polly for a better voice experience, you will need to create accounts on the respective websites and enable the apis.