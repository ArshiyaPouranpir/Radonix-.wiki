# Wiring and Internal Circuit of the Controller

Table (1) summarizes the internal circuitry of the Radonix controller board.

| Terminals                | Terminal Identification | Description                                                                                              |
|--------------------------|-------------------------|----------------------------------------------------------------------------------------------------------|
| Ethernet connection      | Computer Connection     | To communicate with a computer under TCP/IP protocol, please refer to section 2.2.1 for more information. |
| DC24V, DC0V              | Power Supply            | For the main power supply of the controller, please refer to section 2.2.2 for more information.          |
| Input connector          | Digital Inputs          | For communication with external controllers, please refer to section 2.2.3 for more information.           |
| Output connector         | Digital Outputs         | For communication with external controlled devices, please refer to section 2.2.4 for more information.    |
| Output Analog & PWM      | Analog and PWM Outputs  | For communication with external controlled devices, these outputs create a continuous value between 0 and 10 volts. Please refer to section 2.2.5 for more information. |
| Axis                     | Axis                    | For communication between the controller’s axes and servo and stepper motors, please refer to section 2.2.7 for more information. |
| Handwheel                | Handwheel               | It is designed for communication with a handwheel, please refer to section 2.2.7 for more information.    |
| RS485 communication connector | RS485               | For communication with RS_485, please refer to section 2.2.7 for more information.                        |

**Table (1) – Wiring and Internal Circuit of the Controller**

## Communication with a Computer

The PC-Pro-Lan and PC-Smart series Radonix controllers communicate with a computer using the TCP/IP protocol and are connected through an Ethernet connection in a standard manner. (Refer to Figure 2) Standard CAT5 and CAT6 cables, up to 30 meters in length, can be used for communication. The wiring on both sides of the cables is depicted in Figure 3.

⚠️ Keep in Mind that it is advisable for the path of the communication cable to not be in close proximity to high voltage cables and to not be exposed to pressure or impact along its route.

![Figure 2 – LAN cable](<https://www.radonix.com/wp-content/uploads/2023/06/Screen-Shot-2023-06-29-at-14.31.21-e1688038429582-300x143.png>)

![Figure 3 – Wiring of LAN cable](<https://www.radonix.com/wp-content/uploads/2023/06/Screen-Shot-2023-03-13-at-14.06.56-PM-300x215.png>)

## Power Supply

The Radonix controllers are connected to the power supply via a 3-pin terminal. The positive terminal (24+) is connected to the positive pole of the power source, and the negative terminal (GND) is connected to the negative pole. (Refer to Figure 4 for the GND connection)

![Figure 4 – Power Supply Connector](<https://www.radonix.com/wp-content/uploads/2023/06/Screen-Shot-2023-06-29-at-14.35.58-300x216.png>)

⚠️ Power Connector: The positive pole of the controller is protected by a diode, which prevents damage to the controller if the poles are switched. The electronic circuit diagram of the controller is depicted in Figure 5.

![Figure 5 – Schematic of the Electronic Power Supply Circuit](<https://www.radonix.com/wp-content/uploads/2023/06/Screen-Shot-2023-06-29-at-14.38.47-223x300.png>)

The power supply voltage for PC-Pro models should be between 18 and 28 volts, and for PC-Smart models it should be between 12 and 24 volts, requiring a current of fewer than 0.5 amps. Switching power supplies are the most suitable type for the Radonix controllers because they are not significantly affected by changes in network voltage. It is recommended to use 24V switching power supplies to power the Radonix controllers.

Calculating Power Supply Current: To determine the required power supply current in the electrical panel, the current consumption of each element connected to the power supply must be calculated. For example, if there are 4 relays, 3 pneumatic solenoid valves, and a controller in a switchboard, the current consumption can be determined using Ohm’s law (V=I*R).

The electric currents should be calculated and their sum considered as the current of the power supply, along with a confidence factor of a few percent. For example, if the current consumption of the relays is 0.1A and that of the solenoid valves is 0.25A, the total current can be calculated as follows:

Total current = controller current + relay current + solenoid valve current
IT = 0.5 + 4 * 0.1 + 3 * 0.25 = 1.65A

Therefore, by choosing a 2A power supply, a good reliability factor will be maintained.

## Power Consumption of Significant Elements

It is important to calculate the current consumption of elements that impose a significant load on the power supply. Elements such as brakes, servo motors, and pneumatic valves are examples of such elements. The power consumption of these elements can be calculated using an ammeter or by using Ohm’s law (V=I*R). The ohmic resistance of each element can be measured using an ohmmeter and then, considering the source voltage, the equivalent current consumed by each element (I=V/R) can be calculated.

## Digital Inputs

The digital inputs of Radonix controllers are named as I.[n], where n is a number greater than zero and represents the input number. These inputs are isolated by optical couplers and have low noise tolerance due to their low impedance. (Figure 6)

![Figure 6 – Digital Inputs](<https://www.radonix.com/wp-content/uploads/2023/06/Screen-Shot-2023-06-29-at-14.44.46-300x169.png>)

The digital inputs on Radonix controllers have the capability to switch between NPN and PNP modes depending on the output of the device or sensor. The mode changeover switch must be set to PNP position for devices with PNP output and NPN position for devices with NPN output. The internal circuit schematics for both NPN and PNP modes on PC-Pro and PC-Smart models can be seen in Figures 7 and 8.

**Digital input schematic in NPN mode for PC-Pro models:**

![Figure 7.1 – Schematic of Digital Inputs in NPN and PNP Mode in PC-Pro Models](<[insert image link here](https://www.radonix.com/wp-content/uploads/2023/06/Screen-Shot-2023-06-29-at-14.50.17-300x227.png)>)

**Digital input schematic in PNP mode for PC-Pro models:**

![Figure 7.2 – Schematic of Digital Inputs in NPN and PNP Mode in PC-Pro Models](<https://www.radonix.com/wp-content/uploads/2023/06/Screen-Shot-2023-06-29-at-14.53.44-300x247.png>)

**Digital Input Schematic in NPN and PNP modes in PC-Smart models:**

![Figure 8 – Schematic of digital inputs in NPN and PNP modes in PC-Smart models](<https://www.radonix.com/wp-content/uploads/2023/06/Screen-Shot-2023-06-29-at-15.21.32-300x211.png>)


In various branches of industrial automation, there are equivalent terms for PNP and NPN. Some examples of these terms include:

NPN = Sink = Low Active

PNP = Source = High Active

Is done by connecting the positive terminal of the device to the input terminal and the negative terminal to the common terminal (GND). In PNP mode, the connection is done by connecting the negative terminal of the device to the input terminal and the positive terminal to the positive power supply (+Vcc). The wiring diagrams for these connections are shown in Figures 9 and 10.

**Connection of digital inputs with switchboard elements in NPN mode in PC-Pro models:**

![Figure 9.1 – Connection of digital inputs with electrical panel elements in NPN and PNP mode in PC-Pro models](<https://www.radonix.com/wp-content/uploads/2023/06/Screen-Shot-2023-06-29-at-15.27.37-300x129.png>)

**Connection of digital inputs with switchboard elements in PNP mode in PC-Pro models:**

![Figure 9.2 – Connection of digital inputs with switchboard elements in PNP mode in PC-Pro models](<https://www.radonix.com/wp-content/uploads/2023/06/Screen-Shot-2023-06-29-at-16.02.33-300x125.png>)

**Connection of digital inputs with electrical panel elements in NPN mode in PC-Smart models**

![Figure 10.1 – Connection of digital inputs with electrical panel elements in NPN mode in PC-Smart models](<https://www.radonix.com/wp-content/uploads/2023/06/Screen-Shot-2023-06-29-at-16.07.45-300x217.png>)

**Connection of digital inputs with electrical panel elements in PNP mode in PC-Smart models**

![Figure 10.1 – Connection of digital inputs with electrical panel elements in PNP mode in PC-Smart models](<https://www.radonix.com/wp-content/uploads/2023/06/Screen-Shot-2023-06-29-at-16.13.27-300x221.png>)

## Digital Outputs

The digital outputs of Radonix controllers are named O.[n], where n is a numerical identifier greater than zero and represents the output number. These outputs are protected in PC-Pro models against short-circuits and heat generated by high currents. If any of these events occur, an O-Error error is indicated on the board by the red LED, and all outputs are disabled by the controller. In PC-Smart models, the outputs are relays with a 1-amp contact, and 24-volt bipolar zener diodes are taken into consideration for protection against overloading.

**PC-Pro Models:**

![Figure 11 – Digital Outputs](<https://www.radonix.com/wp-content/uploads/2023/06/Screen-Shot-2023-06-29-at-16.24.26-e1688045263461-300x76.png>)

**PC-Smart Models:**

![Figure 11 – Digital Outputs](<https://www.radonix.com/wp-content/uploads/2023/06/Screen-Shot-2023-06-29-at-16.24.26-1-e1688045363946-300x77.png>)

⚠️ In PC-Pro models, under no circumstances should the outputs be connected to each other for high current flow or to create circuit paths, as the controller considers this as an error and will immediately turn off all outputs.

The maximum current output for PC-Pro models is around 300mA, and for PC-Smart models is approximately 1A. Therefore, if we plan to set up a device with a higher current, we must use a relay.

The internal circuit of the digital outputs in PC-Pro models is shown in Figure 12.

![Figure 12 – Internal circuit of digital outputs](<https://www.radonix.com/wp-content/uploads/2023/06/Screen-Shot-2023-06-29-at-16.39.29-185x300.png>)

The connection of digital outputs with electrical panel elements in NPN and PNP modes for both PC-Pro and PC-Smart models can be seen in Figures 13 and 14.

![Figure 13 – Connection of digital outputs with electrical panel elements in NPN and PNP mode in PC-Pro models](<https://www.radonix.com/wp-content/uploads/2023/06/Screen-Shot-2023-06-29-at-16.43.01-300x118.png>)

![Figure 14 – Connection of digital outputs with electrical panel elements in NPN and PNP mode in PC-Smart models](<insert image link here>)

## Analog and Bandwidth Modulation Outputs

Radonix controllers in PC-Pro models have analog and PWM outputs which are shown as AO.[n] and PWM.[n] respectively, while PC-Smart models only have analog outputs shown as A[n], where n is a number greater than zero.

The analog outputs produce a continuous value between 0 and 10 volts.

**PC-Pro models:**

![Figure 15 – Analog and PWM outputs](<insert image link here>)

**PC-Smart Models:**

![Figure 15 – Analog and PWM outputs](<insert image link here>)

⚠️ These outputs are protected against a short connection to the negative power supply terminal and grounded electricity, but a direct connection to a voltage higher than 10 volts will cause damage to them.

The electrical circuit diagram of the analog outputs is shown in Figure 16.

**Electronic circuit schematic of analog outputs in PC-Pro models:**

![Figure 16 – Electronic Circuit Diagram of Analog Outputs](<insert image link here>)

**Electronic circuit schematic of analog outputs in PC-Smart models:**

![Figure 16 – Electronic Circuit Diagram of Analog Outputs](<insert image link here>)

How to connect the analog outputs is shown in Figure 17.

![Figure 17 – Analog Output Connection](<insert image link here>)

⚠️ Please note that the analog inputs and outputs are highly sensitive to noise due to their high impedance. Therefore, it is better to keep the analog communication cables away from strong voltage cables and noisy components. Use a twisted pair cable to establish communication and avoid using single-wire cables for analog communication, preferably use multi-wire or twisted pair cables.

## Analog Inputs

Radonix controllers in the PC-Smart models have analog inputs named A[n], where n represents a number greater than zero. The voltage range of these analog inputs is 0 to 10 volts.

**PC-Smart Models:**

![Figure 18 – Analog Inputs](<insert image link here>)

The electronic circuit schematic of analog inputs in PC-Smart models is shown in Figure 19.

![Figure 19 – Analog Inputs](<insert image link here>)

## Axes

Axes in Radonix controllers are numbered and named Axis[n]. Only active axes are allowed, and inactive axes are not. The connection between the controller and the DB servo motors or stepper motors for the axes is established through connector 15, as shown in Table 2 and Figure 20.

![Figure 20 – Connector](<insert image link here>)

**Table (2) – Pinouts**

The function of axle pins in Radonix controllers:

1. +VCC
2. Direction –
3. Direction +
4. Pulse –
5. Pulse +
6. Servo On
7. Servo Ready
8. Encoder Zero

The detailed information about each pin can be found in the original documentation.

## Handwheel and Serial Communication

The 9-pin connector in the Radonix controllers (PC-Pro models, excluding the Pro LAN 3AS model) is used for communication with the handwheel and RS485 connection. In the PC-Smart models, there are two separate connectors (6 and 4 pins, respectively) for the handwheel and RS485 communication.

**PC-Smart Models:**

![Figure 25 – Communication pins with the Encoder and RS485](<insert image link here>)

**PC-Pro Models:**

![Figure 25 – Communication pins with the Encoder and RS485](<insert image link here>)

The internal circuit of the RS485 communication pins in the PC-Smart and PC-Pro models is shown in Figure 26.

![Figure 26 – Internal circuit of RS485 communication pins](<insert image link here>)

The internal circuit of the handwheel communication pins in the PC-Pro models is shown in Figure 27, while the internal circuit of the handwheel communication pins in the PC-Smart models is shown in Figure 28.

![Figure 27 – Internal circuit for communication pins with the handheld](<insert image link here>)

![Figure 28 – Internal circuit for communication pins with the handheld](<insert image link here>)

![Figure 29 – The schematic equivalent of the internal circuit of the controller for communication with the handwheel](<insert image link here>)

Please refer to the original documentation for more detailed information and pin connections with the handwheel.

**Note:** The analog input is only available in the PC-Smart model controllers.
