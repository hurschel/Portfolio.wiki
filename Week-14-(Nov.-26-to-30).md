Monday: On Monday, our main task was to figure out how to wire our SPI connections properly to our SparkFun MiniGen Signal Generator so that we could transmit a frequency to the speaker. With the help of Mr. Harlow, we went through two different schematics to determine how to do this properly. 

[[images/mib_schematic.jpg]]

[[images/speaker_schematic.JPG]]

We figured out that two of the wires (previously, we had known of only one) coming out of the function generator were pointless, and had to unplug another one of the wires. This left us with one wire going to SDA, one wire going to PWR, one wire going to SCL, and one wire going to ground. We resolved to remove the other wires at some point but decided to wait in case we needed them later.

[[images/color_to_pin.JPG]]

We also opened up the tube and moved the sensor so that the position to which the seal would home was closer to another plate, making the seal tighter against the inside of the tube. We also attempted to start implementing the code for the speaker by importing `speaker.py`, but weren't able to make much progress by the end of the period. Our goal for the next day was to play a sound.

Tuesday: After checking once more that the wiring for the function generator was set up properly, we continued with our efforts to use `speaker.py` to control the speaker. We ran into the problem that we needed an address and a chip number for the speaker. Since we didn't know how we were supposed to find these values, one thing that we tried was using `i2cdetect` in Termit on the pi. It showed us that no devices were being detected to be connected to the Pi through SPI. 

[[images/spi_detect.JPG]]

We were very confused for most of the period, and spent a lot of time looking through the old Arduino code for the values that we needed. One value that we thought might be the address for the speaker was 0x28, but we weren't sure, and had no idea what to use as the chip number, and didn't have much success that day as a result. For the next day, we planned to find the chip number and address, figure out how to commit our code in a new repository, finally make a sound, and manipulate the duration/volume of the sound.

Wednesday: On Wednesday, we asked Mr. Harlow how we could find the chip number and address to use for the speaker. He told us that we didn't require those values for the amplifier that we were using, however, so instead of using `speaker.py`, Sunil and I were able to just use the send_data() and sendFreq() functions.

[[images/send_data_and_freq.JPG]]

Once we had that figured out, we were able to make the speaker play a sound. For the rest of the period, we focused on making new UI in the kivy file so that we could easily change the volume and frequency of the sound. We weren't able to change the sound, because we needed to use the digital potentiometer, and we weren't sure how yet.

Thursday: On Thursday, we were focusing on two main things: adjusting the volume and committing the code. Near the start of the period, we focused more on committing our code, and Nathan helped us by setting up a local repository on our surface. However, we weren't sure how to transfer our files to the pi, and decided to wait until the next day to figure out how to commit our code. After that, we spent a long time looking up information about the speaker that we were using, and found its spec sheet. However, it didn't have any information about the address and register that we need provide in our code.

Friday: On Friday, we spent most of our time figuring out how to commit our code to our new github repository, NewNewKundtsTube. At the start of the period, we accidentally deleted our code when trying to push, but luckily we were able to recover it, since they were still open in PyCharm. We gave up on the repository that we had used the previous day, NewKundtsTube, and decided to start fresh. We decided that next week, we will start off by figuring out how to adjust the speaker's volume. We had been given a list of instructions by Ken, but felt like we were more likely to finish the process of setting up the repository than figuring out how to change the volume in one day.