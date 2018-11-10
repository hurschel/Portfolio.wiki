Monday: On Monday, we continued to work on the amp. We were able to send data and didn't have any errors, but couldn't get the speaker to actually produce any sound. At one point, we received a schematic and an example of one of our boards' wiring from Molly, but we weren't able to determine exactly which wire went where. We guessed that there are some issues with our I2C connections, but thought that our SPI connections were correct. Unfortunately, we had no way to actually test these theories. Another problem that we encountered was that we needed to input a chip number when creating an `FG()` object, and we had no idea what to use.

[[images/speaker_board.JPG]]
_an image of the board_

[[images/speaker_schematic.JPG]]
_a schematic detailing the board's connections_

Tuesday: Since we were unable to make any progress with the speaker, we decided to work more on the seal. Instead of just using the "Seal" button that we had been using up until then, we decided to make a slider in kivy so that we could more easily manipulate the motion of the seal motor. When we tried to make the seal motor move, it would rotate in the right direction, but was extremely jittery, noisy, and barely had net movement in the right direction.

Wednesday: Sunil and I were fairly unproductive on Wednesday, as we were pretty stumped by our problems with both the seal and the speaker. However, we guessed that the seal wasn't working because of mechanical issues. One thing that we noticed was that the metal rods that are supposed to hold one of the acrylic plates surrounding the seal in place was crooked and would twist when we moved the piston motor.

Thursday: Since we thought that our problems were motor-related, we got the idea to use test motors to verify whether or not we were correct. We started off by using a random motor (connected to port 2) but then we used a KL17H247 stepper motor, which we expected would perform more similarly to the seal motor, which is a KL17H249. It worked perfectly, and just to confirm that there wasn't an issue with the ports, we switched the 247 to port 0, which our seal motor had been on before, and it still worked as it had on port 2.

Friday: On Friday, we continued to test the KL17H247 motor with the test code inside of the Motor Test folder within UnitHardwareTesting as well as our own code. We messed around with the current that we supplied to the motors, and by comparing the performance of the KL17H249 motor to the KL17H247, we concluded that our KL17H249 motor was broken, and that we would have to disassemble the project to replace the motors. We held off on doing that on Friday, however, because we wanted to confirm our course of action with Mr. Harlow.