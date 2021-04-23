# With Expo
Expo has allowed us to run the application on several different device types. Expo is a framework that allows us to build our project is such a way that we can create a cross platform application. 

1. If you don't already have it, download the Expo Client app on your phone from the Google Play Store, or download Expo Go from the Apple Store. The app should look something like this:

> ![](https://miro.medium.com/max/1182/1*RbCYA0c27SF8sB3piKil_g.png)

2. Open the command line or a terminal on your computer and navigate to where you cloned the repository. Then navigate into the /frontend_2 folder: `cd Fall2020-Group09/frontend_2/`

3. Make sure you have all the necessary dependencies installed by typing `npm install`. npm will automatically look for and download any missing packages.

4. From here, you can start expo using the command `npm start` or `expo start` (whichever you prefer). 

5. A QR Code should appear in the terminal for you to scan with your device. Additionally, a new window in your browser should also open with the same QR Code to scan. (These two QR Codes are equivalent to each other, so it shouldn't matter which one you choose)
    * **Android Users**: Open the Expo Client app to scan the QR Code
    * **IOS Users**: Open the camera app on your device, scan the QR Code and click the Expo Go popup to open the application

### Trouble Shooting
Make sure you installed [Node.js](https://github.com/ucfcs/Fall2020-Group09/wiki/Getting-Started#installing-nodejs) and [Expo](https://github.com/ucfcs/Fall2020-Group09/wiki/Getting-Started#installing-expo) as mentioned in [Getting Started](https://github.com/ucfcs/Fall2020-Group09/wiki/Getting-Started).

If you're having issues loading the application, make sure that both the computer and device your trying to load the app on are on the same (wifi) network. 

You can also try changing the connection type on the web browser that opened from LAN to Tunnel or Local.

> ![](https://aws1.discourse-cdn.com/business5/uploads/expo/optimized/2X/a/acd47a86e9492d41d234818525353360582326dd_2_518x500.png)

Occasionally when the application loads or refreshes on your device a bottom bar is loaded that won't disappear and blocks the tab navigation. This is something that the Expo App does, to fix this exit out of the app on your device and reopen it. 

### Exit
To stop running Expo on your terminal (command line) press `CTRL + C` on your keyboard and it should end. 

# Building an APK
(Note: requires expo-cli to be installed. See [Installing Expo](https://github.com/ucfcs/Fall2020-Group09/wiki/Getting-Started#installing-expo))

An APK file, similar to an exe file on Windows, is a standalone version of the application that can be run on an Android device. 

1. Navigate to the front end folder: `cd frontend_2`
2. Then run `expo build:android`
3. Select “apk” and press enter. 
4. If asked to upload a keystore, select “Let Expo handle the process”. 
5. Expo should begin building an APK file and provide a download link when the process is finished.
 
For more information, see [https://docs.expo.io/distribution/building-standalone-apps/ ](https://docs.expo.io/distribution/building-standalone-apps/ )