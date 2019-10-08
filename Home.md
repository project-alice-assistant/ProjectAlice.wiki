## What is Project Alice
Project Alice is a smart home assistant completely based on [Snips](https://snips.ai) that is modular and extensible. Snips runs entirely offline and therefor **guarantees** your privacy.

To go further we've built on top of Snips to propose some online alternatives and fallback, that are all disabled by default.

## How does it work
It works by simply installing Project Alice on your device. It was meant to run on a Raspberry Pi 3, but it runs on the second version as well. Our installer takes care of everything so you don't need to mess with drivers, packages, versions, pip, sudo, python or whatever.
Project Alice comes with 5 pre installed modules but you can extend this by adding others which you can find on [https://github.com/project-alice-powered-by-snips/ProjectAliceModules](https://github.com/project-alice-powered-by-snips/ProjectAliceModules)
Voice recognition works on a hotword basis. Your device is constantly listening to its surrounding, waiting for a hotword to be spoken. When that hotword is spotted, your device will start listening to what you tell it, trying to transpose that sound you produce with your mouth into a written text. Once the capture is done, the device will try to understand what you just said, through a Natural Language Understanding process and will return its conclusion to Project Alice that will take care of giving you the information or execute the action you asked

## Is this free
Yes it is free. It is published under GPLv3 which means you have to open source your modifications and return it to the community. We do not make any money with this, this is entirely done on our spare time and is subject to constant evolution. We sometimes get thirsty, or sometimes burn our hardware hard testing the next gen stuff we try to add, so we **[do appreciate donations](https://paypal.me/Psychokiller1888)**

## Is Snips involved in this
**NO**. Snips has nothing to do with this and are not responsible for any support or guidance towards this project. Although, I am very close to the Snips team as a Snips Supermaker. **Please do not contact Snips for Project Alice support**

## Is this legal
Yes, of course. We use different libraries that are open source as well. As Psycho has a very close relation with Snips, we made sure everything we did implement in Alice is respectful and approved by Snips.

## Copyright
Project Alice ships under GPLv3, it means you are free to use and redistribute our code but are not allowed to use any part of it under a closed license. Give the community back what you've been given!
Regarding third party tools, scripts, material we use, I took care to mention original creators in files and respect their copyright. If something has slept under my supervision know that it was in no case intended and is the result of a mistake and I ask you to contact me directly to solve the issue asap.