Monday: On Monday, I worked on moving our Raspberry Pi to a different setup, which involved crimping wires and troubleshooting. At one point, we were confused why our display wasn't turning on, but then we discovered that we didn't have our image in the Pi. We spent the rest of the time working with Blake and Alex on the air guitar.

Tuesday: On Tuesday, Sunil and I got our image back, and resumed our work on the robotic arm. Nathaniel and Dylan had borrowed it so that they could test something with their robotic arm, and while they were working with our image, they edited part of the `board.py` file, which ended up fixing the main problem that we had been having with our arm. After we got our image back, the arm would move up and down without waiting for the next arm-moving function to be called.

[[images/boardpy.png]]

Wednesday: On Wednesday, we spent all of our time trying to make the sensors in the upper and lower towers work so that our arm could automatically detect where the metal ball was. We used one program, which I believe was named `input_output.py` to test whether or not our Pi was properly reading information from the sensor. With some help from Nathan, we determined that the cause of our problem was likely that the Pi was not closing GPIO for the pins after reading them, which caused it to return false for every reading but the initial one. I spent much of the period searching through files in the Raspberry Pi to find something that would allow us to close the GPIO on the pins after reading them. Using `gpio.cleanup()` served this purpose, but stopped the program after its use, which was not what we wanted. We were unable to reach a solution by the end of the period, and, for the time being, gave up on trying to find a solution.

[[images/input_outputpy.png]]

Thursday: I was absent on Thursday.

Friday: On Friday, we first got our Surface tablets. We spent the entire period working to set them up so that we could remotely access our Raspberry Pi's. We ran into a few problems that prevented us from being able to do this successfully. For some reason, when we attempted to edit a file to change the IP address of the Raspberry Pi, the changes that we made to the file didn't actually have any effect.