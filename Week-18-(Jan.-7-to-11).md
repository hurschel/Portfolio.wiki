Monday: Because Sunil and I wanted to see what waveforms should be produced when we send I2C values to the digital potentiometer, and we anticipated that we would have better luck using an Arduino board and code that we knew had worked in the past, we got an Arduino Mega and uploaded the old code onto it. 

[[images/arduino_mega.jpg]]

Because there were many files on our surface with different locations than they had on the computer on which the Kundt's Tube files were stored previously, Sunil and I, with Ken's help, had to do some troubleshooting to determine how to properly refer to each one in the code. This work carried over into the next day.

Tuesday: Using the logic analyzer, which we connected to SCL and SDA, Sunil and I observed the waveforms for each one. We saw a pulse on the SCL line prior to every bit's transfer through SDA, which displayed a value between 0 and 63. We plan to compare these waves to the ones that we see when we run the code through the RPi to check whether or not it is working properly.

[[images/logic_analyzer_potentiometer.jpg]]

[[images/arduino_waveform.jpg]]

Wednesday: We went back to using the Raspberry Pi. After running a program intended to make the speaker alternate between being muted and playing at max volume, like we did with the Arduino Mega, we noticed that no signals were being sent through SCL or SDA.

Thursday: Absent

Friday: Absent