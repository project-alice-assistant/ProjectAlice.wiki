### WARNING --- This is an alpha release! It is subject to major changes and the target audiance is people with some knowledge of their devices, coding and basic stuff! ---


It's pretty simple!

- Flash your sd card with latest raspbian stretch lite. You don't need the desktop! Buster is not yet supported but shall soon
- Setup the ssh and the wifi connection: https://www.raspberrypi.org/forums/viewtopic.php?t=191252
- Plug your microphone and speakers. If you do use devices such as respeakers, matrix or others, they are supported
- SSH to your device. For windows users, I do recommend Kitty, a Putty brother with auto reconnection and login: http://www.9bis.net/kitty/?page=Download
- Setup your raspberry: `sudo raspi-config`: Change the password, set your timezone, expand your main partition, enable SPI and I2C, force the audio on 3.5mm jack if needed.
- Install git: `sudo aptitude install -y git`
- Get the latest Project Alice installer: `wget modules.projectalice.ch/Installer -O ~/painstaller.sh
- Make it executable: `sudo chmod +x painstaller.sh`
- Run it! `sudo ./painstaller.sh`

The installer will guide you through the install process. Note that for now, the installer only support main unit installing and we are working on a better, more polished experience. Installing will take time! We are installing many different things and especially Python 3.7. You do not need to optimize it when the question comes! For the time being, do no install snips-google-asr as it is deprecated by Snips and will most likely be removed. We are working on oour own solution.

While the installer is working, take a tour to [https://console.snips.ai](https://console.snips.ai), create yourself an (new) account. Keep the login, password and username in mind, Alice needs to know them! If you intend to use Google Wavenet or Amazon Polly for a better voice experience, you will need to create accounts on the respective websites and enable the apis.


### Easy install
- Download our prefabricated Raspbian stretch image
 - This image has nothing more than Python 3.7 preinstalled along with ProjectAlice
 - User is "pi" and password is "umbrella"
- Flash the image to your SD card
- Create a file on boot, name it "ProjectAlice.yaml"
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
version: 1.0
################################################

# If you place this file into /boot after a first initialization it won't overwrite your settings unless you set this to true
forceRewrite: false

# By setting the next paramater to true, ProjectAlice will also install all the required dependencies
doGroundInstall: false

# Base configs
wifiNetworkName: 
wifiWPAPass: 
wifiCountryCode: CH

deviceName: default
soundPlaybackAndRecordEnabled: true


# Connection
mqttHost: localhost
mqttPort: 1883
snipsConsoleLogin: 
snipsConsolePassword: 
intentsOwner: # Your Snips registered nickname
snipsProjectId: #Leave blank for the first time. If you've been running Alice before you can find this id in your config.py

# hardware - Turn only one to true!
audioHardware:
    usbMic:             false
    respeaker2:         false
    respeaker4:         false
    respeaker6MicArray: false
    respeaker7:         false
    respeakerCoreV2:    false
    googleAIY:          false
    googleAIY2:         false
    matrixCreator:      false
    matrixVoice:        false
    aiy:                false

# Capture
micSampleRate: 44100
micChannels: 1

# System
useSLC: true # Whether to install Snips Led Control or not. SLC is the best way to manage your device leds if you have any
stayCompletlyOffline: false
keepASROffline: false
keepTTSOffline: false
moduleAutoUpdate: true
webInterfaceActive: false
newDeviceBroadcastPort: 12354 # You should leave this by default, but who knows

# Project Alice
activeLanguage: en # 'en', 'fr' or 'de'. For more, we seek helpers ;-)
activeCountryCode: US # The language country code
baseCurrency: CHF
baseUnits: metric # Either 'metric', 'kelvin' or 'imperial'
enableDataStoring: true # Telemetry data, such as temperature, pressure, humidity and others depending on your sensors can be kept in an internal database for forecast or AI use
autoPruneStoredData: 1000 # Set to max entries to keep, 0 to disable pruning
probabilityTreshold: 0.5 # If an intent returns less confidence score than this it will be considered as not understood
shortReplies: false # If set to true Alice will only answer with shorter answers, when available
whisperWhenSleeping: true # If set to true Alice will whisper instead of using short answers when you are sleeping. Currently only available with Amazon TTS
asr: snips # Either 'snips' or 'google'
tts: amazon # Either 'pico', 'snips', 'mycroft', 'amazon' or 'google'
ttsType: female
ttsVoice: Joanna

# Amazon Polly
awsRegion: eu-central-1 # https://docs.aws.amazon.com/en_us/general/latest/gr/rande.html
awsAccessKey: 
awsSecretKey: 

# Github - Github limits the api calls to 60 per hour unless you create a token (free) for your account
# Github is used to keep your modules up to date and install new ones as well as updating Project Alice
# This is not mendatory but strongly recommanded https://help.github.com/en/articles/creating-a-personal-access-token-for-the-command-line
githubUsername: 
githubToken: 

# Google
# If you are using Google as ASR and/or TTS you need to create an account on their console and activate the API
# for speech recognition and/or text to speech. Once activated, choose to create a service account and paste the
# content of the file here
googleServiceFile: {}

...
```