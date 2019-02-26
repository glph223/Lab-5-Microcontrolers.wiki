# Lab 5 - Microcontrollers

## By: Greta Phillips and Alyssa Kelly

### Summary
The purpose of this lab is to learn the basics on microcontrollers. The open-source hardware platform that was used for this lab was Arduino as the microcontroller.
 
### Materials
* several different sizes of resistors
* wires
* breadboard
* potentiometer
* red LED

### Assembly Procedures

#### Part 1:
A unity gain inverting amplifier circuit was constructed as follows: 
![](https://github.com/glph223/Lab-4-Op-Amps/blob/master/IMG_7138.jpg)_figure 1_

The voltage divider was driven with a positive voltage supply, and the potentiometer was adjusted, while both the Vin and Vout side of the operational amplifier were connected to voltage probes, to determine the saturation point of the given circuit.



#### Part 2:
A moderate gain inverting amplifier circuit was constructed as follows: 
![](https://github.com/glph223/Lab-4-Op-Amps/blob/master/IMG_7137.jpg)_figure 2_

The same steps as part 1 were used to determine the saturation point. 


### Part 3: 
A high gain inverting amplifier circuit was constructed as follows: 
![](https://github.com/glph223/Lab-4-Op-Amps/blob/master/IMG_7139.jpg)_figure 3_

The same steps as part 1 were used to determine the saturation point. 

### Test Equipment
* Global Specialties Model 1301A D.C. Power Supply
* Fluke 87V Digital Multimeter 

### Test Procedure

#### Part 1: 
The voltage divider was driven with a positive voltage supply. Adjusting the potentiometer affected the input voltage to the op amp. Data of both Vout and Vin of the op amp was collected using voltage probes for various points from 0V to the saturation point of the amplifier. After these points were collected and the saturation point was reached, the supply on the potentiometer was switched to the negative voltage supply and the same tests were performed. A plot was made of Vout vs. Vin values for both the positive and negative inputs was made and is shown in the test results section.

![](https://github.com/glph223/Lab-4-Op-Amps/blob/master/Screen%20Shot%202019-02-20%20at%202.45.43%20PM.png)

#### Part 2: 
The same test was performed in Part 2 as Part 1. The collected data was plotted in the test results section.

![](https://github.com/glph223/Lab-4-Op-Amps/blob/master/Screen%20Shot%202019-02-20%20at%202.46.12%20PM.png)

#### Part 3: 
The same test was performed in Part 3 as Parts 1 and 2. The collected data was plotted in the test results section.

![](https://github.com/glph223/Lab-4-Op-Amps/blob/master/Screen%20Shot%202019-02-20%20at%202.46.25%20PM.png)

### Test Results
These graphs show a comparison of Vin to Vout. First, the saturation points were determined. This was found by turning the potentiometer to the highest point where the Vin could increase but the Vout was constant. Once this was found the appropriate points above and below were found to show the relationship. This process was completed for all three parts. It can be seen in part 3 that the graph does not look like parts 1 and 2. This is due to the high gain value in the op-amp. 

Part 1:
![](https://github.com/glph223/Lab-4-Op-Amps/blob/master/Screen%20Shot%202019-02-20%20at%202.39.23%20PM.png)

Part 2:
![](https://github.com/glph223/Lab-4-Op-Amps/blob/master/Screen%20Shot%202019-02-20%20at%202.39.31%20PM.png)

Part 3:
![](https://github.com/glph223/Lab-4-Op-Amps/blob/master/Screen%20Shot%202019-02-20%20at%202.39.38%20PM.png)


### Discussion

Pictured below are the six total circuits analyzed for this lab. The bottom three operational amplifier circuits are the ones under consideration in Part 4. The bottom three circuits represent an integrating op-amp, a differentiating op-amp and a voltage follower op-amp.

![](https://github.com/glph223/Lab-4-Op-Amps/blob/master/IMG_1456.jpeg)

Pictured below are the sketched input and output wave forms for the 100Hz sine, square and triangle waves for each of the three aforementioned op-amp circuits analyzed in Part 4. 

![](https://github.com/glph223/Lab-4-Op-Amps/blob/master/IMG_0089.jpg)

As seen in the above image, both the integrating and differentiating circuits performed as expected. The integrating op amp takes the input signal, integrates it, and graphs a series of output values. The differentiating op amp takes the input signal, takes the derivative, and plots a series of output values. 

Operational amplifier circuits have a limit with respect to maximum construct able closed loop gain. This gain is set by the resistor values in the circuit (R1 and R2). Therefore, the gain set by an op amp is entirely dependent in the resistor values chosen.  

The unity gain and moderate gain LM741 op amps were symmetric with regards to the positive and negative voltage performance because the saturation points for those two circuits were further away from the minimum and maximum voltage outputs, whereas the high gain amplifier had a smaller window that included the minimum and maximum output voltage values and therefore a more sensitive saturation point and fewer values on either side of the saturation value to account for the symmetry between the positive and negative voltage sides. 

Overall, each amplifier circuit did not exhibit any statistically significant deviation from the expected output gain. The unity gain amplifier with an expected gain of (62k/62k) = 1, produced an experimental gain value of roughly 1, seen through the slope of the graph from test results Part 1. The moderate gain amplifier with an expected gain of (330k/8.2k) = 40.24, produced an experimental gain of approximately 41.67 as seen through the graph in test results Part 2. The high gain amplifier with an expected gain of approximately (1.5M/1k) = 1500 produced an experimental gain of roughly 1200. Overall, no statistically significant data points were observed.