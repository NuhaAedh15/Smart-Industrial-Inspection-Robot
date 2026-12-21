# Smart Industrial Inspection Robot

A team IoT project that simulates a robot traveling between four inspection stations. Node-RED handles the simulation and serves an operator dashboard. MQTT carries telemetry, robot state, alerts, and operator commands between the robot and control center.

## Dashboard

![Smart Robot Control Center showing the robot inspecting Station B](dashboard.jpg)

Monitor temperature, gas, obstacle status, battery level, and robot location. The dashboard supports **Go**, **Stop**, **Return Home**, and **Reset** and displays how the robot responds. The simulator prioritizes emergency halt, then low-battery return, then obstacle handling, then operator commands.

## Run locally

1. Start a local MQTT broker such as Mosquitto on port 1883 and start Node-RED on the same machine.
2. In Node-RED, choose **Import**, select [flows.json](flows.json), import all four tabs, and click **Deploy**.
3. Open http://localhost:1880/robot-dashboard and click **Go** when the dashboard shows fresh sensor readings and safe conditions.
4. In the Sensors & Safety Checks tab, trigger the **Warning Sensor Test** or **Critical Gas Test** to see an alert and check the robot's response.

The flow uses standard Node-RED nodes and the MQTT broker at `127.0.0.1:1883`. The dashboard uses built-in HTTP and Template nodes.

## Flow tabs

| Tab | Role |
| --- | --- |
| Sensors & Safety Checks | Simulates readings and evaluates hazards. |
| Robot Movement & States | Simulates station transitions, charging, and responses to commands. |
| Control Center | Receives MQTT messages and prepares the current dashboard view. |
| Operator Dashboard | Serves the dashboard, live data, and command endpoints. |
