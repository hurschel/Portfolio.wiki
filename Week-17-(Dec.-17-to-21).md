Monday: We worked along with Miles for most of the day. We started off by finding a new wire for chip select and then attaching the proper connector. We soldered the new wire to the breadboard and also cut, stripped, and re-soldered one of the SPI wires that was soldered very poorly before. 

[[images/repaired_SPI_wire.JPEG]]
_The messed up wire_

We tried using the same code that we had been using, since we were told that we didn't need to make any changes to our code in order to use chip select, but we were still unable to produce a sound on the speaker. From there, we decided to use the logic analyzer to determine what the output of the function generator was.

[[images/breadboard_logic_analyzer.JPEG]]
_The logic analyzer wired to the function generator_

We determined that although the input to the function generator was correct, it wasn't outputting any of the values that we told it to.

Tuesday: We worked with Miles again. He noticed that although I2C entered a reset mode, we never exited reset, so none of the values that we sent were going through. Exiting reset, although not solving our volume problems, fixed the problems that we were having with SPI, allowing us to send frequencies to the speaker. We decided to try to get volume to work the next day.

Wednesday: We started working on the code sending volume values through I2C. Since we didn't know which I2C port was being used, we used a for loop to test all of the ports up to 21. Nothing changed. From there, we tried to send the data using different functions, trying to use multiple `write_spi_byte()`'s instead of `write_data_list()`.

Thursday: Instead of working on software, we decided to test our hardware on Thursday. We made sure that everything was wired correctly, using schematics that we had (one of the digital potentiometer and one of the RPIMIB). We then took an oscilloscope from Mr. Miller's room and, after learning how it worked, found that no signal was making its way through the digital potentiometer.

Friday: Since we were fairly lost at this point, we tried some more troubleshooting. We used print statements and `i2cdetect -y 1`, and noticed that no I2C devices were found. However, we didn't gain anything from our troubleshooting, since we found out that `i2cdetect` can't find devices that are connected through the multi-interface board, only those that are directly connected to the board.