This page contains a list of functional (FR) and non-functional (NFR) requirements for Green Guardian, grouped by milestone. The milestones, as well as each issue of a requirement, are listed below:

### [Milestone 1](https://git.chalmers.se/courses/dit113/2023/group-3/green-guardian/-/milestones/1#tab-issues)
Implement WIO TERMINAL sensor data processing. <mark>(Sprint 1)</mark>

- **FR-1**: The system shall be able to receive sensor data from the seeed built-in light sensor, GROVE Moisture sensor and GROVE Temperature Sensor.

  - #2 : Setup pin modes for GROVE components.
  - #3 : Receive data from ~~GROVE Light Sensor~~ Seeed built-in light sensor
  - #4 : Receive data from GROVE Moisture Sensor.
  - #5 : Receive data from GROVE Temperature Sensor.

- **FR-2**: The system shall be able to process sensor data.

   - #6 : Develop a data processing algorithm for the ~~GROVE Light Sensor~~ Seeed built-in light sensor
   - #7 : Develop a data processing algorithm for the GROVE Moisture Sensor.
   - #8 : Develop a data processing algorithm for the GROVE Temperature Sensor.

### [Milestone 2](https://git.chalmers.se/courses/dit113/2023/group-3/green-guardian/-/milestones/2#tab-issues)
Implement WIO TERMINAL GUI data display. <mark>(Sprint 1)</mark>

- **FR-3**: The system shall allow users to see a summary of all sensor data on the WIO TERMINAL.

   - #9 : On the WIO terminal, create a panel for sensor data display.
   - #10 : Implement a function to retrieve and store sensor data.
   - #11 : Determine the format and layout of the sensor data summary.
   - #12 : Provide error handling for unexpected or missing sensor data.

### [Milestone 3](https://git.chalmers.se/courses/dit113/2023/group-3/green-guardian/-/milestones/3#tab-issues)
Implement WIO TERMINAL sensor data transmission. <mark>(~~Sprint 1~~ Sprint 2)</mark>

- **FR-4**: The WIO terminal shall be able to transmit the sensor data to the external PC.

   - #13 : Establish communication protocol between WIO terminal and PC.
   - #14 : Implement data formatting for transmission to PC.
   - #15 : Test data transmission between WIO terminal and PC.
   - #16 : Develop error handling system for failed data transmission.

### [Milestone 4](https://git.chalmers.se/courses/dit113/2023/group-3/green-guardian/-/milestones/4#tab-issues)
Implement PC GUI display of GROVE component sensory data <mark>(~~Sprint 1~~ Sprint 3)</mark>

- **FR-5**: The system shall allow users to see a summary of all sensor data on the external PC.

   - #17 : On the PC app, create a panel to visualize sensor data.
   - #18 : Develop code to display sensor data in real-time.

- **NFR-1**: The system shall display collected data in an organized manner.

   - #19 : Ensure that the data is easily understandable and useful for users.

### [Milestone 5](https://git.chalmers.se/courses/dit113/2023/group-3/green-guardian/-/milestones/5#tab-issues)
Implement system alerts and notifications. <mark>(Sprint 2)</mark>

- **FR-6**: The system shall send alerts when a sensor reading for a plant is not within an optimal range.

   - #35 : Develop a mechanism that triggers sending alerts when light intensity levels and/or moisture levels fall outside the optimal range for a plant.
   - #36 : Develop a mechanism that turns of the sound alarm by pressing a button on the wio terminal.

- **NFR-2**: The system shall produce clear and distinct notification/alert sounds.

   - #25: Create distinguishable and recognizable alerts.

### [Milestone 6](https://git.chalmers.se/courses/dit113/2023/group-3/green-guardian/-/milestones/6#tab-issues)
Implement WIO TERMINAL GUI display for WiFi and MQTT broker connectivity. <mark>(Sprint 2)</mark>

- **FR-7**: The system shall allow users to see WiFi connectivity process on the WIO terminal.

   - #26 : Create a "establishing WiFi connectivity" display on the WIO GUI.
   - #27 : Create a WiFi connectivity failure and success display the WIO GUI.

- **NFR-3**: The system shall clearly inform user of potential WiFi connectivity issues and solutions.

   - #28 : Create GUI display text that informs users of potential WiFi connectivity issues and solutions.

- **FR-8**: The system shall allow users to see MQTT broker connectivity process on the WIO terminal.

   - #29 : Create a "MQTT broker connection processing" display on the WIO GUI.
   - #30 : Create a MQTT broker connectivity failure and success display the WIO GUI.

- **NFR-4**: The system shall clearly inform user of potential MQTT broker connectivity issues and solutions.

   - #31 : Create GUI display text that informs users of potential MQTT broker connectivity issues and solutions.

### [Milestone 7](https://git.chalmers.se/courses/dit113/2023/group-3/green-guardian/-/milestones/7#tab-issues)
Implement GUI starting screen on the WIO terminal. <mark>(Sprint 2)</mark>

- **FR-9**: The system shall display a unique interactable screen on launch.

   - #32 : Create a start-up screen that loads on bootup.
   - #33 : Implement functionality for two buttons, online and offline.

### Milestone 8
Implement user control over comprised plant types. <mark>(~~Sprint 2~~ Sprint 3)</mark>

- **FR-10**: The system shall determine if a plant is within optimal range based of a history of its data values.
 
   -  #: Develop a mechanism that triggers alerts based off a plants light/moisture data history.

- **FR-11**: The system shall allow users to manage plant types.

   -  #: Create a function to instantiate and initialize plant objects.
   -  #: Implement UI for changing a plant type.
   -  #: Implement backend functionality for changing a plant type.

- **FR-12**: The system shall operate differently based on the plant type.

  -  #: Determine optimal ranges for each plant type and update system to reflect those values.

### Milestone 9
Implement settings PC GUI. <mark>(Sprint 3)</mark>

- **FR-13**: The system shall provide additional functionality on the PC app.
   - #: Implement UI for changing system settings.
   - #: Implement functionality for changing system settings.

### Milestone
Implement WIO TERMINAL state configuration. <mark>(Sprint 3)</mark>

- **FR-**: The system shall support configuration management.

   - #: Implement a configuration file for storing and retrieving system settings.
   - #: Develop a configuration validation system to ensure that the entered data is valid and consistent.
   - #: Implement a configuration change log to track modifications made to the system settings.
   - #: Design a user interface for setting up the initial configuration of the plant caring system.

### Milestone
Implement commands PC GUI. <mark>(Sprint 3)</mark>

- **FR-**: The system shall allow the users to send commands to the system from an external device.

   - #: Implement a user interface for sending messages/alerts to the system.

- **FR-**: The system shall allow users to switch between automatic mode and manual mode for the lightness of the led light.

   - #: Implement a user interface that can display options for a user to switch between automatic and 
        manual mode.
   - #: Implement logic that allows a user to switch between automatic and manual 
        mode.

- **FR-**: The system shall allow users to manually turn on/off the light bulb led light in manual mode.

   - #: Implement a user interface that can display options for manual adjustment of on/off state for the 
        light bulb led light.
   - #: Implement logic that allows a user to manually adjust the on/off state for the light bulb led 
        light.

- **FR-**: The system shall allow users in manual mode to set an on/off time schedule for when light is to be 
turned on.

   - #: Implement a user interface that can display options for setting a on/off time schedule for the on- 
        state of the light bulb led light.
   - #: Implement logic that allows a user to set a on/off time schedule for the on- 
        state of the light bulb led light.


## Note :notebook: 
The milestones and requirements listed above will be linked to their respective issues as they are created.

Other issues are listed here:
- #20: Change light sensor pin mode configuration
   - This was a change to the source code that we had to make since the GROVE Light Sensor was not working as intended. It's values were inaccurate and the output occasionally got bigger even in complete darkness. We are now using the Arduino Seeed Terminal's built-in light sensor itself.
   - The affected issues are #3, #6.
- #21: Rework GitLab project templates
   - The templates for bugs and requirements on GitLab were not ideal for our team, as they did not include all the necessary fields or included fields that was not relevant. As a result, we decided to rework the templates for our team to track and manage issues more effectively.
- #37: Refactor code to use TFT draw instead of sprite
   - While developing the Wi-Fi connectivity system for the Wio terminal, we found out that the spr drawings on the LCD get overridden by the rpcWiFi.h package, which is important to establish a Mqtt connection with the external PC. Other Wi-Fi libraries have been tested, however, no desirable outcomes were achieved, resulting in having to replace all instances of spr.
---

Ready to take a break from our requirements? Head back to the [home page](home) for more information about Green Guardian.
