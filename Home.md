Welcome to the Ultrasonic-zynq7000-based-system wiki!
1. Introduction
 Sound Navigation and Ranging systems, more commonly known as Sonars are a technology
that depend on the fact that sound propagates well underwater, this phenomenon is actually used
by some water species like dolphins and whales for communication and echolocation.
2. Sound Underwater Specifications
 This section is to discuss some of the sound specifications during its travel underwater, these
specifications include:
- Spherical Spread:
 The acoustic Wave propagates as a spherical Wave, and the Intensity of the wave I decreases
with the square of distance covered 𝑅^2
for a Wave that is Reflected and returns to a receiver:
𝐼 ~ 𝑅^4
- Absorption:
The wave is attenuated in the water medium because of the minerals and the viscosity, the
absorption depends mainly on the frequency of the sound; the lower the frequency the lower the
absorption.
- Refraction:
 As we go deeper in the water the temperature changes, so the refractive index of the water
layer changes leading to changes in the velocity of propagation of sound waves in water.
These changes make the water layer as if they were different mediums and the sound is
refracted as it passes through them.
- Reflection and Scattering:
The sound is reflected when it collides with a different medium, the relation between the
refracted sound and the reflected sound is a function of Z, which is the Characteristic
Impedance of the medium. [1]
3. Principles of Sonar
 Before going inside the details of sonar systems, one has to differentiate clearly between
two main types of sonar systems. The first type is active sonar. It is when a signal is sent then
reflected and received again. In contrast, the second type is passive sonar. It is about
receiving the signal from the body to be imaged. In passive sonar it uses different
technologies to receive ultrasound waves but can’t transmit it. [2]
 Regarding active sonars, some important processing to the signal are done where:
- To determine the Range: we measure the time delay between the start of sending and the
end of receiving the signal. As we know the speed of propagation, we can determine the distance. The sent waves are in the form of pulses with pulse width Tp for better accuracy
decrease the pulse width.
- To determine the Direction: narrow bandwidth antennas are used with high frequency.
Then the exact position of the object is determined from the different time delays to different
receivers with known spacing between them.
- Imaging SONAR: when we have multiple objects and need to make a full scan of their
positions.
- Signal Processing stages:
- Pulse compression
- Beam forming
- Detection
- Position estimation
- Classification of target. [1]
 Continuing clarification of sonar systems terminologies, there are some important concepts that
should be known for these vital systems.
- Colors: The colors in sonar images are used to determine how far the objects are.
- Echo: It is the reflected sound wave.
- Echo return: The time for the sound wave to return to the sensor. [3]
![sidescan-vs-sas-800](https://github.com/user-attachments/assets/e8b1e989-ebd6-4a20-b41e-d47d597b39a4)
5. Sonar Applications
 Sonar is such an essential system nowadays. It has many applications with vital roles in
people’s life. As we know that sonar could be used in many fields such as military and medical
field, so as we can use it to Echocardiograms use ultrasound to create images of the heart,
helping in the diagnosis and monitoring of heart diseases and for Abdominal Imaging:
Ultrasound can visualize organs such as the liver, gallbladder, spleen, pancreas, and kidneys to
detect abnormalities like tumors, stones, or cysts and also for Musculoskeletal: It helps in
diagnosing injuries and conditions related to muscles, tendons, ligaments, and joints .
So we could use the ML (Machine learning) to compare our sonar result with the perfect image
which we save in the database to know where is the injury or the tumor , We could say it will be
self-checking sonar to make it easy for diagnosis. [2]
6. What Beamforming is
 It can be considered one of the essential stages in sonar systems. It can be defined as the design
of spatial filters with high directivity in both transmitting or receiving. Each received value is
given a pre-determined weight depending on the sensor it comes from. It should be noted that
these sensors have to be away from each other for an appropriate distance to avoid the
construction of grating lobes. When receiving the signal, especially when dealing with passive
sonars, time difference of arrival (TDOA) should be calculated to estimate the wavefront. Also
the direction of arrival (DOA) which is the angle from which the strongest power comes is to be
determined to properly analyze the data. [7]
7. FPGA signal processing for sonar applications
 FPGAs are increasingly used in sonar systems for signal processing due to their superior
performance and lower power consumption compared to traditional DSPs. They avoid the Von
Neumann architecture bottleneck and now include silicon-optimized, high-precision math
functions for specific applications. This shift allows designers to rely on logic providers for
optimized processing solutions, simplifying complex system management. [8]
 As FPGAs advance in density and performance, more signal-processing functions, such as
waveform generation and signal correlation, can be integrated into sonar systems' front-end
components. This integration, particularly with complex beam-forming algorithms, significantly
increases design complexity. [8]
 Sonar applications require various DSP functions near the receiver, which can benefit from
FPGA implementation for speed and performance improvements. FPGAs offer flexibility for
floating-point arithmetic through standard logic cells, RISC embedded processors, or dedicated
floating-point multipliers. FPGA providers and third-party developers supply efficient floatingpoint operators, Fourier-transform tools, and filter compilers as IP. [8]
 The migration of high-frequency signal up conversion and down conversion into the digital
domain and the same FPGA or ASIC that handles baseband processing enhances signal accuracy
and speed. Digitizing signals closer to the RF or acoustical transceiver front end reduces analog
vulnerabilities and improves design flexibility with dynamic filtering and conditional algorithms.
 Modern FPGAs offer flexibility in power consumption management and support advanced
techniques. Modern FPGAs efficiently implement complex algorithmic math functions with
support for embedded processors and IP cores. Tools for translating C code to hardware
languages enable designers to optimize and transfer operations from main processors to FPGA
hardware, enhancing flexibility in radar and sonar system design. [8]
 Implementing FFTs in FPGA logic offers advantages in prototyping, scalability, and design
flexibility for systems exceeding DSP capabilities. FPGAs enable optimal balance between speed
and logic elements, supporting massively parallel implementations to reduce latency.
Comprehensive FFT design tools facilitate scalable designs, allowing scripted logic distribution
among multiple FPGAs and automatic generation of numerical coefficients with floating-point
accuracy. Vendors like Altera provide internal tools, reference designs, and core IP wizards to
aid in complex transformations, focusing on multi-element beamforming and waveform
generation.[8]
References
[1] R.Hansen, Course materiel to INF-GEO4310, University of Oslo, 2012
[2] A.Moeini, “ Sonar system” [Online], Available: https://www.slideshare.net/slideshow/sonarsystem/56062845
[3] Imagenex. SONAR THEORY AND APPLICATIONS [Online]. Available:
https://imagenex.com/assets/images/downloads/sonar_theory.pdf
[4] Sea View Systems. What are the differences in the sonars that you use?
[Online]. Available: https://www.seaviewsystems.com/questions/what-are-the-differences-inthe-sonars-that-youuse/#:~:text=An%20imaging%20sonar%20is%20typically,a%20spot%20or%20pencil%20beam.
[5] Ocean Exploration. Multibeam Sonar [Online]. Available:
https://oceanexplorer.noaa.gov/technology/sonar/multibeam.html#:~:text=Multibeam%20sonar
%20is%20a%20type,seafloor%20or%20detect%20other%20objects.
[6] Wikipedia. Diver detection sonar [Online]. Available:
https://en.wikipedia.org/wiki/Diver_detection_sonar#:~:text=The%20leading%20sonar%20technol
ogy%20for,forming%20in%20its%20signal%20processing.
[7] T.Lundeström “Matched field beamforming applied to sonar data,” FOI [Online], March 2009.
Available: https://www.foi.se/rest-api/report/FOI-R--2731--SE
[8] Kenny, R. (2008) ‘FPGA signal processing for radar/sonar applications’. rfdesign.
https://vlsi.iet.unipi.it/~saponara/oldradar/FPGA%20signal%20processing%20for%20radar.pdf
The Ultrasonic System Architecture
1. Introduction
Ultrasonic systems nowadays play a vital role in everyday life. Upon this fact, ultrasonic
systems development possessed a big concern in order to improve the outputs and gain more
pros. This document is to discuss the architecture of one of these systems with taking into
consideration to have a reasonable potential in this system to be developed in the future.
 The mentioned system counts mainly on making use of the powerful tool – FPGA – and the
embedded ADC macros in it. Although these boards are capable of carrying out the whole
project as in [1], one has to consider to set the system to be user friendly. So, out of this fact, the
FPGA was supported with an embedded system led with a microcontroller as well as a
companied software ( GUI ).
2. The Process Flow
 The master in this system is going to be the software ( GUI ). Once the user wants to start
detecting- or measuring the distance far from – an object, all he has to do is to order the
microcontroller to start the detection- measuring distance -process. After that, the
microcontroller should order the FPGA to start sending the ultrasonic waves using the AMBAAXI4 protocol. The FPGA then is to send a compatible signal with the desired voltage level to
the electroacoustic transducer(s). Next, the transducer is going to send the results to the FPGA
through the ADC block and the FPGA should process these results to the microcontroller. The
last thing is communicating this output again to the GUI. The flow can be expressed clearly in
Figure 1.
3. The Development Flow
 Divide and conquer is an efficient way in the development process of this system. The first
thing to start with is to test only the presence of an obstacle (digital output) through using a
single transducer. Secondly, the system is to be developed to compute the distance based on the
readings received from the electroacoustic transducer and passed through the ADCs to the
FPGA. After that, another transducer can be added to use it with the first one to apply and test
the phase shifting techniques and the power changing for two transducers instead of just one.
Eventually, the system can be upgraded through the addition of a transducers array and applying
beamforming techniques on them. It should be noted that the last step can be added to the future
work in case of tight timetable.
4. Components Needed
With referring to [2], it was concluded that using Xilinx Zynq SoC would make the work on
this system more efficient due to:
➢ The board is mainly FPGA which is as mentioned the base of this system.
➢ The board contains two channel ADC connector providing the system with the needed
ADC blocks.
➢ Xilinx FPGAs is favorable for the hardware team due to their experience in using
Vivado HLS tool.
➢ The ARM host in the Zynq board which will save buying an extra microcontroller for
the processing steps.
 Secondly, MCUSD16P40B12RO or 250ST180 electroacoustic transducers are considered
compatible with this system since they are:
➢ Controlled by the input voltage level.
➢ Are very effective in attenuating signals outside of their operating range. [2]
 The last component needed is a proper amplifier, since the output HIGH voltage from the
FPGA isn’t sufficient for the transducers to operate at their full power. [2]
 The aforementioned components cancel the need for their replacing in case of adding any extra
transducer and have the potential to work effectively during the first stages of the system
development or even after adding the transducers array.
![Screenshot 2024-10-10 015827](https://github.com/user-attachments/assets/c37d9da7-cf5e-4146-b02d-258569464529)
FPGA Sector Block Diagram
1. Introduction
 The FPGA board plays a vital role in the required sonar system. It also interfaces the whole
system with the external world represented in the transducers. Moreover, it gets the data received
ready to be processed properly through the other system sectors. This document is to clarify the
internal structure of the FPGA sector as well as the role of each part inside this subsystem.
2. FPGA Subsystem Revealing
2.1. The Subsystem Explanation
 The FPGA subsystem was divided internally into blocks each with an essential role in the
whole process. Starting from the interfacing with the microcontroller part till the dealing with the
ADC present in the Zynq board, each step has a responsible module for it.
 As Figure 1 shows, the system consists of 7 (8) blocks, but it should be noted that the red ones
are out of the scope of the FPGA subsystem although the dealing with them is a must. Each
Block role can be expressed as follows:
▪ AMBA AXI 4.0 Interface: This represents the exchange way of the data to and from the
microcontroller sector. The exchanged data are either orders coming from the GUI sector
and need to be executed or received data from the transducers and needed to be returned
back once more to the GUI as a system output. Using this very protocol would make use
of the hardened AXI protocol present in the board.
▪ Decoder: This module would be responsible for the decoding of the payload received
from the AXI block. It would be activated only when receiving orders from the GUI
sector. Its role is to obtain the data sent by the AXI block, translate it into specific predetermined signals and eventually send them to the control unit. These signals were
suggested to be (on, off, increasing or decreasing the output power, etc..).
▪ Control Unit: The most important block which has contact with most of the subsystem
blocks as well as the control on them. Firstly, it has a communication link with the
decoder to receive the GUI orders. It has communication link and control on the ADC
block to properly adjust the transducers. It has communication with the buffer to get the
filtered received data as well as control on it to determine when exactly it is supposed to
receive this data. Eventually, it has a direct link with the AXI interface to send the
received data.
▪ Buffer: This represents the interface between the FIFO and the control unit. The data
received from the transducers are stored in the FIFO as they are received. The buffer role
is to process these data through applying averaging techniques to detect noise presence as
well as setting an ID for each transducer and each sending GUI order. The memory
blocks in the board whether normal memory or FIFO can be used to save LUTs for the
system logic.
 FIFO: This memory is for the storage of the received data from the ADC and to be read
from through the buffer. FIFOs present in the board can be used instead of using the
LUTs which there saving is important for the system logic.
▪ ADC: This module is to convert the received data from the transducers into bits with a
rate of 10 times the transducer frequency.
▪ The transducers and the amplifiers: They are the ultrasonic senders and receivers
controlled by the FPGA present in the control unit
▪ DAC (Suggested component): It can be added to decrease the level of whether
increasing or decreasing the power level to give more degrees of freedom for the user.
![Screenshot 2024-10-10 015927](https://github.com/user-attachments/assets/ace8c102-51c7-43c0-8c72-8fe96053ff2b)
