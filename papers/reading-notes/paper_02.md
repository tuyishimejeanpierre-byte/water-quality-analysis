### Paper 02: Wireless Sensor Networks for Water Quality Monitoring and Control within Lake Victoria Basin 

1. ## Research problem

This paper addresses the challenges of traditional water-quality monitoring, which involves collecting samples and taking them to laboratories. This process is expensive, time-consuming and does not provide real-time information. The researchers wanted to develop a wireless system that could monitor water quality automatically and share the results with users.


2. ## Study location and scope
The study focuses on the Lake Victoria Basin, which is shared by Uganda, Kenya, Tanzania, Rwanda and Burundi. 
The research was published in 2014 and mainly involved developing and testing a wireless water-quality monitoring prototype.


3. ##  Water-quality parameters measured
The system measured four parameters:
- pH: Measures how acidic or alkaline the water is.
- Temperature: Measures how hot or cold the water is.
- Dissolved Oxygen (DO): Measures oxygen available in the water.
- Electrical Conductivity (EC): Indicates the ability of water to conduct electricity.

4. ## Sensors and their specifications
The researchers used four sensors:
The order of parameters their sensor models and range is shown as seen below
# Parameter 
pH
EC
DO
Temperature.

# Sensor model
Atlas ENV-40-pH	
Atlas ENV-40-EC-K0.1	
Atlas ENV-40-DO	
DS18B20	

# Range
0-14
0.1–50,000 µS/cm
0–20 mg/L
-55°C to +125°C

5. ## Embedded system architecture
- Microcontroller: Arduino Mega 2560 for sensor nodes and Arduino Uno for the gateway.
- Sensor node: Contains sensors, GPS, microcontroller, battery and wireless module.
- Gateway: Receives information from sensor nodes and forwards it to the central system.
- Communication technology: ZigBee (XBee modules) and GPRS/SMS.
- Storage: 1 GB memory card and MySQL database.
- Power supply: 3.7 V rechargeable battery supported by a 10 W solar panel.

6. ## Calibration methods
The sensors were calibrated at the Lake Victoria water-quality laboratory in Mwanza, Tanzania, with help from a laboratory technician. This was done to ensure that the sensors produced accurate readings. But the paper does not explain the exact calibration procedures used.

7. ## Data collection and transmission
The system collects measurements automatically every 20 minutes. The sensors send their readings to the Arduino, which processes the information and sends it wirelessly to the gateway. The gateway then forwards the information to the WaGoSy database through GPRS/SMS. Users can access the results through a web portal or mobile phones. The sensor nodes enter sleep mode between measurements to save battery power.

8. ## Experimental results
The researchers tested the system in the field and found that it could successfully collect and transmit water-quality information.

The results showed that:
- The system could measure all four parameters.
- Data could be viewed through graphs and tables.
- Measurements were collected every 20 minutes.
- The system cost approximately US$1,250, compared to another commercial system costing US$3,400.
The authors concluded that the system was promising but needed further testing.

## conclusion
This paper provides a practical foundation for designing an IoT-based water-quality monitoring system and demonstrates how sensors, microcontrollers, GPS, wireless communication, gateways and databases can work together to collect and transmit environmental measurements.
