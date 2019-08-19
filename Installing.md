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