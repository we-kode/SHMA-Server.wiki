# Windows
## Installation
As this project does not provide any binary files you have to build your app yourself or use one provided by someone else. So check the information provided there to install your app. For example you maybe need to install one publisher certificate to your local cert store before you can install the app.

## Configure firewall
![grafik](https://github.com/we-kode/SHMA-Server/assets/12197236/2626bbd5-09b7-4f73-ab99-aae379c51147)

Give access to the ports you use to stream audi, so clients can connect to them. To do it open the firewall settings.

1. Go to `Advanced settings`
2. Click on `Incoming rules` and create a new rule for both protocols `TCP` and `UDP`
3. Choose the ports you use to stream on and the port you use on the configuration of your app.

You may have to do different or additional steps depending on your installed software and system.

## Give access to microphone

In Windows 10 and above you have to give permission on the app to use the microphone. Open settings and go to `Privacy and security` Choose `microphone` and give access to your server app.

Other audio input devices may need permission too. Consult google if you don't know how to do it.