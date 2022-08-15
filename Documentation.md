A library for ESP32 chips that gives information about unknown pwm signals.

You can get the duty cycle and frequency of input pwm signals (**Maximum 3 different signals**). This library uses MCPWM module in ESP32 which is responsible for generating PWM signals. This module also has a feature named capture; Which is an independent submodule with its own timer unit, registers and stuff. By configuring this submodule, timer register will save the number of timer unit ticks from start until the next voltage level change (this can be set to rising edge or falling edge / **ONLY ONE EDGE AT A TIME, EITHER RISING EDGE OR FALLING EDGE**).

MCPWM unit is independent from main cores, therefore only thing that a core needs to do is doing a light ISR function from a time to time; 
which also can be disabled after getting the information you wanted. 

Create a PWM_Analyzer object which either only receives GPIO number of the input signal pin as constructor argument or MCPWM_UNIT number and GPIO number of the input signal pin.

Any comments or suggestions are welcome.
