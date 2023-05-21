Welcome to Green Guardian's User Manual page! In this space, we've consolidated everything you need to configure to navigate and utilize Green Guardian. 

It's recommended to follow these instructions in the order provided to ensure a smooth and error-free installation process. Goodluck!

- [IDE Installation](https://git.chalmers.se/courses/dit113/2023/group-3/green-guardian/-/wikis/User%20Manual#ide-installation): We begin by installing Arduino IDE, a crucial software needed to integrate our code into your system.
- [Libraries Installation](https://git.chalmers.se/courses/dit113/2023/group-3/green-guardian/-/wikis/User%20Manual#libraries-installation): Next, we need to ensure your Arduino IDE is loaded with the necessary libraries for successful code compilation.
- [MQTT Installation and Configuration](https://git.chalmers.se/courses/dit113/2023/group-3/green-guardian/-/wikis/User%20Manual#mqtt-installation-and-configuration): To enable communication between the PC app and the Wio Terminal, we make use of MQTT.
- [Wio Terminal Installation](https://git.chalmers.se/courses/dit113/2023/group-3/green-guardian/-/wikis/User%20Manual#wio-terminal-installation): This is where we bring your Wio Terminal to life by uploading the Green Guardian code onto it.
- [PC app Installation](https://git.chalmers.se/courses/dit113/2023/group-3/green-guardian/-/wikis/User%20Manual#pc-app-installation): This section guides you through the steps of building and installing the PC application using Maven.
- [Configuring the Sensor Pins](https://git.chalmers.se/courses/dit113/2023/group-3/green-guardian/-/wikis/User%20Manual#configuring-the-sensor-pins): To ensure accurate data collection and proper functionality of the system, it's important to correctly set up and connect the sensor pins.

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

**If port 1883 is used by another service, choose another port number that a service is not using.**

<img src="uploads/7c5b6e335c35eb64c1a4f38d1c8cf969/2023_05_21_16_15_48_mosquitto.conf_Notepads.png" height="400px">

**Disclaimer**: If prompted with an Administrator Permission problem, copy the file into your Desktop then make the changes in that copy. Delete the original file from the Mosquitto directory, and move your copy into it.

4. Restart your computer to apply the changes.

# Wio Terminal Installation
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

5. In `GreenGuardianMain.ino`, navigate to line 68 and replace the 0s with your IPv4 address - obtained by running ipconfig in your Terminal on Windows. And set the port to what you've configured in your mosquitto.conf file.

<img src="uploads/1300949aa0f6609b82e002bdae4c55cd/2023_05_21_19_40_08_.png" height="400px">
![Untitled](uploads/466ae286b6ad9f839919fe86ba1713be/Untitled.png)

6. In the `wifiauth.h` file, configure your Wi-Fi name and password like so:

![image](uploads/e812a0d04390da196a3403103982543a/image.png) 

**WiFi access point needs to be configured to be using WPA2-personal or lower security setting.**

**The computer and the Wio terminal needs to be connected to same WiFi so that they can communicate within the same local network.**

7. Connect your Wio Terminal to your computer with the provided USB to USB-C cable, and select the Board on the drop down menu:

![image](uploads/b5dc39e97070a6379027a935a5dc0131/image.png)

8. Finally, upload your code into the Wio Terminal:

![Untitled](uploads/8685f6ed2c7c69e76656ebb50c4ceab7/Untitled.png)

# PC app Installation
In this section we'll walk you through the steps to build and install the PC application using Maven.

Ensure you have [Java 20](https://www.oracle.com/java/technologies/javase/jdk20-archive-downloads.html) and [Maven](https://maven.apache.org/download.cgi) installed. If you have problems with installing Maven, [here](https://phoenixnap.com/kb/install-maven-windows) is a recommended guide.

1. Within your Terminal, navigate into the cloned Green Guardian directory using `cd path/to/green-guardian/`

2. Run the command `mvn clean package` to clean the project, compile the source code, and package the code into a deployable artifact. A new subfolder `target` should be created.

3. Navigate into the `target` folder and run `java -jar green_guardian-1.0-SNAPSHOT-jar-with-dependencies`

4. Now the Green Guardian application should be running.

# Configuring the Sensor Pins
Here are the steps to correctly set up and connect the sensor pins for your components. This is a crucial step to ensure accurate data collection and proper functionality of your system. You'll need multiple jumper wires to connect them.

The List of Required Sensors:

- Arduino Wio Seed Terminal [:link:](https://wiki.seeedstudio.com/Wio-Terminal-Getting-Started/)
- GROVE Light Sensor [:link:](https://wiki.seeedstudio.com/Grove-Light_Sensor/)
- GROVE Moisture Sensor [:link:](https://wiki.seeedstudio.com/Grove-Moisture_Sensor/)
- GROVE Temperature & Humidity Sensor [:link:](https://wiki.seeedstudio.com/Grove-TemperatureAndHumidity_Sensor/)
- GROVE RGB LED Stick [:link:](https://wiki.seeedstudio.com/Grove-RGB_LED_Stick-10-WS2813_Mini)
- Red LED [:link:](https://wiki.seeedstudio.com/Grove-Red_LED)
- Blue LED [:link:](https://wiki.seeedstudio.com/Grove-Blue_LED)

Use the following sensor map for reference:

<img src="uploads/47c83456cce4d0f4196d865bb72f61fb/Pin_Diagram.jpg" height="500px">

The colors below corresponds to the jumper wires' colors

![image](uploads/3008888dcf87612ccb47b05043d47113/image.png)

On the front of the Wio Terminal, refer to this map:

<img src="uploads/ab02bfbc6d62c065e6f29c6baaa6cd4d/WT-GROVE.jpeg" height="500px">

Connect the **GROVE RGB LED Stick** to BCM3 (left port) and the **GROVE Moisture Sensor** to BCM27 (right port).

---

That's all we have for the User Manual! Head back to the [home page](Home) for something different.