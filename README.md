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



## 3. System Design

The automatic plant watering system is designed using analog electronic components. It consists of several functional blocks, each responsible for a specific task.

### 3.1 Zener Diode Reference Voltage Circuit

A Zener diode-based voltage regulator is used to generate a stable reference voltage for the LM311 comparator. The output of this circuit is connected to the non-inverting (+) input of the comparator. This provides a fixed voltage level against which the soil moisture sensor voltage is compared.

![Zener Diode Reference Voltage Circuit](images/2_zener_regulator.png)

### 3.2 Soil Moisture Sensing and Voltage Divider

A soil moisture sensor probe is used to monitor the moisture level of the soil. The resistance between the sensing tracks changes depending on the moisture level.

A voltage-divider circuit converts this change in resistance into a corresponding voltage signal. A potentiometer is included in this circuit to adjust the voltage-divider output. This allows the soil moisture level at which watering starts to be adjusted.

![Soil Moisture Sensor Voltage Divider](images/1_voltage_divider.png)

### 3.3 Comparator Circuit

The LM311 comparator receives the soil moisture sensor voltage at its inverting (−) input and the Zener-generated reference voltage at its non-inverting (+) input.

When the voltage at the inverting input rises above the reference voltage at the non-inverting input, the comparator switches its output state. This change in output is used to trigger the NE555 timer circuit.

### 3.4 Timer Circuit

An NE555 timer configured in monostable mode controls the watering duration. When triggered by the comparator circuit, it produces an output pulse whose duration is determined by the timing components.

![NE555 Timer Circuit](images/555_timer_block_diagram.png)

### 3.5 Water Pump Driver

A 2N2222A transistor is used as a switching element to control the DC water pump. It allows the timer circuit to switch the pump on and off automatically.

![Transistor-Based Water Pump Driver](images/3_transistor_motor_driver.png)


## 4. Components Used

The following components are used in this project:

- LM311 Comparator
- NE555 Timer IC
- 2N2222A NPN Transistor
- Soil Moisture Sensor Probe
- Potentiometer
- Zener Diode
- Resistors
- Capacitors
- 5V DC Water Pump
- 9V DC Power Supply (Control Circuit)
- 3.7V DC Power Supply (Water Pump)

## 5. Circuit Design and Simulation

### Circuit Diagram

The complete circuit diagram of the automatic plant watering system.

![Complete Circuit Diagram](images/plant_watering_circuit_diagram.png)

### Proteus Simulation

The circuit simulation using Proteus.

![View Proteus simulation file](simulation)


![Proteus Simulation](images/Automatic_plant_watering.SVG)

## 6. Hardware Implementation

The automatic plant watering system was assembled using the components listed above. The following images show the completed hardware implementation.

![circuit on breadboard](images/hardware.jpg)

![hardware implementation](images/hardware_implementation.png)


## 7. References and Credits

This project was developed using the circuit design and explanation provided in the following article as a reference:

- **Article:** [Solar Powered Automatic Plant Watering System](https://www.eleccircuit.com/small-automatic-plant-watering-solar-cell/)
- **Website:** ElecCircuit
- **Author:** Apichet Garaipoom

The circuit was recreated based on the reference design. I used this project as a learning resource to understand the circuit operation and implement it through simulation and hardware.

Credit for the original circuit design goes to the respective author and ElecCircuit.
