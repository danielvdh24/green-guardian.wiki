This page contains a list of functional (FR) and non-functional (NFR) requirements for Green Guardian, grouped by milestone. The milestones are listed below:

### Milestone 1 
Implement WIO TERMINAL sensor data processing. <mark>(Sprint 1)</mark>

- **FR-1**: The WIO terminal shall be able to receive sensor data from the GROVE Light Sensor.
- **FR-2**: The WIO terminal shall be able to receive sensor data from the GROVE Moisture Sensor.
- **FR-3**: The WIO terminal shall be able to receive sensor data from the GROVE Temperature Sensor.
- **FR-4**: The WIO terminal shall be able to process sensor data from the GROVE Light Sensor.
- **FR-5**: The WIO terminal shall be able to process sensor data from the GROVE Moisture Sensor.
- **FR-6**: The WIO terminal shall be able to process sensor data from the GROVE Temperature Sensor.

### Milestone 2
Implement the integration of GROVE components. <mark>(Sprint 1)</mark>

- **FR-7**: The system shall actuate the GROVE components.

### Milestone 3
Implement WIO TERMINAL GUI data display. <mark>(Sprint 1)</mark>

- **FR-8**: The system shall allow users to see a summary of all sensor data on the WIO TERMINAL.

### Milestone 4
Implement WIO TERMINAL sensor data transmission. <mark>(Sprint 1)</mark>

- **FR-9**: The WIO terminal shall be able to transmit the sensor data to the external PC.

### Milestone 5
Implement PC GUI display of GROVE component sensory data <mark>(Sprint 1)</mark>

FR-10: The system shall allow users to see a summary of all sensor data on the external PC.
- **FR-10**: The system shall allow users to see a summary of all sensor data on the external PC.
- **NFR-1**: The system shall display collected data in an organized form.

### Milestone 6
Implement system alerts and notifications. <mark>(Sprint 2)</mark>

- **FR-11**: The system shall send alerts when water levels for a specific plant type are not within an optimal range.
- **FR-12**: The system shall send alerts when a plant’s exposed light intensity levels are not within an optimal range for a specific plant type.
- **NFR-2**: The system shall produce clear and distinct notification/alert sounds.

### Milestone 7
Implement user control over comprised plant types. <mark>(Sprint 2)</mark>

- **FR-13**: The system shall allow users to define plant types. 
- **FR-14**: The system shall allow users to remove plant types. 
- **FR-15**: The system shall allow users to change plant types.
- **FR-16**: The system shall operate differently based on the plant type.

### Milestone 8
Implement WIO TERMINAL state configuration. <mark>(Sprint 2)</mark>

- **FR-17**: The system shall have a default configuration.
- **FR-18**: The system shall retain its latest configuration.
- **FR-19**: The system shall allow the user to set up the initial configuration of the plant caring system by specifying customizable parameters, including the type of plant.

### Milestone 9
Implement PC GUI commands. <mark>(Sprint 2)</mark>

- **FR-20**: The system shall allow the users to send commands to the system from an external device.
- **FR-21**: The system shall allow users to manually adjust the time frame during which the LED light is turned on - overriding the automatic mode.
- **FR-22**: The system shall allow users to send a message/alert from a remote device to the terminal.


## Note :notebook: 
The milestones and requirements listed above will be linked to their respective issues as they are created.

---

Ready to take a break from our requirements? Head back to the [home page](home) for more information about Green Guardian.
