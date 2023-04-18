Welcome to the System Diagram page for Green Guardian. Here, you'll find an overview of our plant health monitoring system and a visual representation of how it all works together.

# Description :notepad_spiral: 
Our plant health monitoring system consists of several key components that work together to provide users with real-time data on the health of their plants. These components include:

- Sensors: We use Seeed's built-in light sensor along with GROVE's moisture and temperature sensors to collect data on the plant's environment.
- Arduino / Wio Terminal: The Arduino board processes the data collected by the sensors and processes it in various ways, it also sends this data to an external device.
- Components: We use various color LEDs and a RGB slider to indicate the needs and current condition of the plant, as well as to aid the plant growth.
- PC App: We have an app that allows users to send component controlling commands to the Wio Terminal and receive alerts when the plant needs attention.
- MQTT: We use MQTT, a standard messaging protocol, to communicate and transfer data between the Wio Terminal and PC App.

# System Diagram :pencil2: 
Below is a visual representation of our plant health monitoring system, Green Guardian.

![greenguardian_system](uploads/a6ed6575c9710f5bd8779a50e680faed/greenguardian_system.jpg)

We hope this diagram gives you a better understanding of how our system works!

---

Tired of the hardware? Go back to the [home page](home) for other information!
