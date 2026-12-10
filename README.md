# Automatic-Plant-Watering-System

## 1. Introduction

Have you ever forgotten to water your plants or wondered whether they actually need water? This project is designed to solve that problem.

The Automatic Plant Watering System is a circuit that checks how much moisture is present in the soil and waters the plant automatically when the soil becomes dry.

The system uses a soil moisture sensor to detect the condition of the soil. Based on the moisture level, an electronic circuit decides whether watering is needed. If the soil is dry, the circuit activates a water pump for a fixed amount of time. Once the set time is over, the pump automatically turns off.

What makes this project interesting is that the entire control system is built using analog electronic components, without using a microcontroller such as Arduino. It uses components like a comparator, a 555 timer and a transistor to detect soil conditions and control the pump.

## 2. How Does It Work?

The working of this system can be understood in four simple steps:

**1. Soil Moisture Detection**

A soil moisture sensor probe is inserted into the soil to detect its moisture level. Dry soil has relatively high electrical resistance between the sensing tracks. As the soil becomes wet, its resistance decreases because the moisture improves electrical conductivity.

**2. Converting Resistance into a Voltage Signal**

A voltage-divider circuit is used to convert the change in soil resistance into a change in voltage. As the soil moisture changes, the resistance of the probe changes, which in turn changes the voltage at the output of the voltage divider. This voltage acts as the sensor signal and is fed to the inverting input of the LM311 comparator.

**3. Moisture Level Detection**

The LM311 comparator compares the sensor voltage at its inverting input with a reference voltage at its non-inverting input. Based on this comparison, it determines whether the soil is dry enough to require watering.

**4. Timer and Water Pump Activation**

When the circuit detects that the soil is dry, it triggers the NE555 timer. The timer is configured in monostable mode, which keeps its output active for a predetermined duration.

The timer output controls a 2N2222A transistor, which acts as a switch for the DC water pump. The pump starts watering the plant and continues operating for the set duration. Once the timer period ends, the pump switches off automatically.

This process allows the system to detect dry soil and water the plant without requiring manual intervention.

### Complete System Block Diagram

The following block diagram illustrates the overall working of the automatic plant watering system, showing how the different stages interact with each other.

![Complete Block Diagram](images/plant_watering_block_diagram.png)



## 7. References and Credits

This project was developed using the circuit design and explanation provided in the following article as a reference:

- **Article:** [Solar Powered Automatic Plant Watering System](https://www.eleccircuit.com/small-automatic-plant-watering-solar-cell/)
- **Website:** ElecCircuit
- **Author:** Apichet Garaipoom

The circuit was recreated based on the reference design. I used this project as a learning resource to understand the circuit operation and implement it through simulation and hardware.

Credit for the original circuit design and reference material goes to the respective author and ElecCircuit.
