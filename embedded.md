1. what is a embedded system?

    Its a specialized computer inside a computer that is designed to do specific tasks - mainly one task within a larger system. Its like a computer inside  a computer. It interacts directly with the hardware.
    
    for example lets take a car abs system, It senses compute then act. so in wheels there is usually a wheel speed sensor. it senses sudden deceleration using any algorithms that is implemented which is release pressure and apply pressure over and over so that the wheel doesn't lock. it happens until the vehicle is stopped. it is done through actuators. actuators are like the muscles of the system, they execute the electrical signals into physical action.
    Each has a processor, memory, software and a hardware interface.   
    
    Characteristics
     1. it does specific tasks, not general functions
     2. It works based on time constraints
     3. software directly interacts with the hardware
     
    Types
     1. Standalone systems
         these works independently i.e it has only one specific function. all decisions will happen inside the system, there is no need of servers or cloud. example- oven.
     2. Real time embedded systems
         This systems must respond within given time constraints. if it misses a deadline the system fails- hard real time. for example - pacemaker. even if it misses the performance degrades then but doesn't cause failure- Soft real time. for example - video streaming.
    3. Network embedded systems
         These type of systems communicate with each other over a network. Example - smart home thermostat. They send their data to cloud so that the thermostat can be controlled using smartphone.
     4. Mobile embedded systems.
         These systems are portable and powered by batteries. for example - smartphones. there are lot of embedded systems inside the smartphone.
    
    Architecture
    It has mainly 6 components.
    1. Micro controller / processor - this is the brain. it takes the decisions.
    2. Memory - It is the storage part of embedded systems. Ram for temporary storage and Rom for program storage.
    3. Input devices - provide data to the systems. sensors, switches etc..
    4. Output devices - these produce actions. LED, monitors.
    5. Communication Interface - Enables the device communication. UART, SPI, I2C.
    6. Power supply
    
    Embedded linux
     
    Embedded Linux is a version of Linux customized to run on embedded devices instead of general-purpose computers.
    
	It is Linux adapted for:
	
	👉 small hardware
	👉 specific devices
	👉 real-time or near real-time operation
	
	Why Use Embedded Linux?
	1. Multitasking
	
	Linux can run multiple programs simultaneously.
	
	Useful for complex embedded devices.
	
	2. Networking
	
	Built-in TCP/IP stack.
	
	Perfect for IoT and connected systems.
	
	1. Device Driver Support
	
	Linux has huge hardware support.
	
	Saves development time.
	
	2. Open Source
	
	Customizable and cost-effective.
	
	What is Firmware?

	
	Firmware is low-level software permanently stored in a device that controls how hardware operates.
	
	It is the software that directly runs on embedded hardware.
	Firmware is the layer that talks directly to hardware.


2. MIcrocontrollers
    
     A microcontroller is a complete computing system integrated onto a single chip, designed for controlling hardware in embedded systems. It integrates cpu, memory, IO Interfaces,peripherals, clock systems- evrything in a single silicon die. It has on-chip ram/rom.The reason Micro-controllers exists is because embedded systems do not need entire computers, it needs low cost low powered systems with precise control and faster responses. fro eg ARM cortex-M
     
     microprocessors are used in pc and they only have cpu plus they need external ram or rom for memory for eg i7.
     
     cpu in inside an MCU is the like the brain- it has ALU , control unit-fetch decode and execute and different registers - PC, Stack pointer, General purpose registers and status registers
     
     Memory - ROM/flash, EPROM, SRAM
     rom/ flash holds the program code or the firmware. SRAM holds the stack and heap code, a temporary memeory and EPROM has stores configurational data.
     
     Pheriperals
     General purpose IOs - input output pins
     timers- used for time measurement
     ADC- to convert analog to digital to read sensor data
     Communication intterfaces - to talk to hardware by mcu
    
    CPU fetches code from firware, uses ram to store variables and respond to interupts while configuring the pheripherals.  Pheripherals genrate interupts when an event occurs.
    
    in embedded systems , some memory doesnt go to ram. when it is being written to these special memories the hardware just reacts.
    
    Think of your house.
	You have:
	
	Address 101 → kitchen
	
	Address 102 → bedroom
	
	Address 103 → light switch
	
	If you “write 1” to address 103…
	
	The light turns ON.
	
	You didn’t store data — you controlled hardware.
	
	In embedded systems:
	GPIO
	
	Timers
	
	UART
	
	ADC
	
	All are controlled using memory-mapped registers.
	
	So firmware talks to hardware by writing to memory addresses.
	
	Memory-mapped I/O =
	Hardware registers behave like memory locations.
	
	Writing to memory = controlling hardware.
	
2. GPIOs

     they are porgrammable pins that act as input and output signals. the can be set as either 1 or 0. output pin sends signals to external devices and input pins reads signals from external devices to mcu.
     
     when these input pins are not connected to anything it gives out random readings.
     
     Pull-up resistor

	Connects pin to Vcc (HIGH).
	
	Default state = HIGH.
	
	When button pressed → connects to GND → becomes LOW.
	
	Pull-down resistor
	
	Connects pin to GND (LOW).
	
	Default state = LOW.
	
	When button pressed → connects to Vcc → becomes HIGH.
	
	pull resistors just gives a default stable state.
4. interupts
    
    interupt is a signal that halts the current operation to handle an urgent event. Peripherals give out interupt signals
4. Timers
    
    it is a device that increase counter values when it recieves a clock pulse. since its frequency is known time can be calculated. if it reaches the said value an event occurs mainly an interupt.
    
    timer concepts
    
    1. prescaler - it divides the frequncy into smaller frequncies to have large intervals. 16 MHz can be prescaled into 1 MHz.
    2. Auto reload value - It is to reset value when it reaches a particular ARR value. ARR is automatic reload register which contains the maximum value so that the timer can be reset when it reaches it.
       
    PWM (Pulse Width Modulation) is a technique used to control power delivered to a device by switching a digital signal ON and OFF very quickly.
    Not all GPIO pins support PWM.

    Only pins connected to timer output channels can generate PWM.
    
    
    A control loop is a system that continuously measures a process, compares it to a desired value, and adjusts the output to minimize error.
    
    UART - unviversal asynchronous reciever/transmitter - like 2 walkies 2 main lines RX andTX to read and to talk. sends data bit by bit
    
    SPI - works like master slave has 4 wires sends data when the clock ticks
    
    I2C - inter intgrated circuits. many devices has one master many slaves. master send adress just that slave responds and they transfer data. 2 wires SDA - data and SCL - clock
    
    power = V I watts
    resistor = ohm
    Volatage= volts
    current= ampere
    ohms law I=V/R
    
    kirchoffs voltage law- sum of voltages in a closed loop is 0
    kirchoffs current law - incoming current = out going current
