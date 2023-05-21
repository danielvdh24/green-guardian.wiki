Welcome to the user manual page! Here, you'll find comprehensive guidance on how to navigate and utilize Green Guardian.

# IDE Installation
The Arduino IDE is an essential tool required to upload and run our code on your system. Here are the steps to follow:

1. Install [Arduino 2.0.4](https://www.techspot.com/downloads/7502-arduino-ide.html)
<img src="uploads/62eeb90e2fa3d6693b3da3c5cf4d9c37/image.png" height="400px">

2. Open your Arduino IDE, click on File > Preferences, and copy the below url into Additional Boards Manager URLs and click OK.
`https://files.seeedstudio.com/arduino/package_seeeduino_boards_index.json`
<img src="uploads/2c3399edb9af2783118bec418ecb11e1/image.png" height="400px">

3. Navigate to Tools > Board > Board Manager and Search for `Wio Terminal` in the Boards Manager and install `Seed SAMD Boards`.
<img src="uploads/3cab6a978abf801c276b6c36ceb270a9/image.png" height="320px">

4. Click on the dropdown menu and select `Select other board and port...`
<img src="uploads/a40f56ca3e0c7ec45e6f09c5275d085e/image.png" height="150px">

   Select the `Seeduino WIO Terminal` Board and click OK

   <img src="uploads/ac8d9c50a4cfec0dabe6114fae9d292a/image.png" height="350px">

# Libraries Installation
Here are the steps to install all the necessary software dependencies and libraries for our code to compile.

On the Arduino IDE, locate the icon for the library manager. 
<img src="uploads/fdc6de5f81a4855095a606cca75c74c9/image.png" height="400px">

Use the search function to find and install the following necessary libraries.

**Disclaimer**: when installing the `rpcWiFi` library, when prompted to install all dependencies needed for the library, click Yes.
- `TFT_eSPI.h` by Bodmer
- `Adafruit_NeoPixel.h` by Adafruit
- `DHT sensor library` by Adafruit
- `rpcWiFi` by hongtai
- `PubSubClient.h` by Nick O’ Leary

# MQTT Installation and Configuration
Our system is built around the MQTT protocol for communication between the PC app and the Wio Terminal, so it's crucial that you download and install the Eclipse Mosquito message broker.

1. Download [Mosquitto](https://mosquitto.org/download/). Please select and install the version that aligns with your specific system requirements.

2. Navigate into the Mosquitto installation directory (default on Windows: `C:\Program Files\mosquitto`).

3. Open `mosquitto.conf` on Notepad, and input the following adjustments under the `General configuration` section. Then save.

`allow_anonymous true`

`listener 1883 0.0.0.0`

<img src="uploads/7c5b6e335c35eb64c1a4f38d1c8cf969/2023_05_21_16_15_48_mosquitto.conf_Notepads.png" height="400px">

**Disclaimer**: If prompted with an Administrator Permission problem, copy the file into your Desktop then make the changes in that copy. Delete the original file from the Mosquitto directory, and move your copy into it.

# Green Guardian Installation
Now we'll guide you through the process of finally uploading the Green Guardian code onto your Wio Terminal. Get ready to bring your terminal to life!

Ensure you have [Git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git) to be able to clone our project.

1. Open your terminal or command line interface.

2. Navigate to the directory where you want to clone the project using the cd command.

3. Now, you have two options to clone the project:

If you have an SSH key: Use the following command to clone the project via SSH:

`git clone git@git.chalmers.se:courses/dit113/2023/group-3/green-guardian.git`

If you don't have an SSH key or prefer HTTPS: Use the following command to clone the project via HTTPS:

`git clone https://git.chalmers.se/courses/dit113/2023/group-3/green-guardian.git`

4. Using the Arduino IDE, navigate to File > Open and select the GreenGuardianMain.ino file inside `green-guardian\GreenGuardianMain`. Two files will be automatically opened in different tabs, `Free_Fonts.h` and `wifiauth.h`.

5. In `GreenGuardianMain.ino`, navigate to line ##



