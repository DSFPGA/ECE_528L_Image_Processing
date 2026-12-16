# ECE 528/L - Robotics and Embedded Systems Lab
**CSU Northridge**

**Department of Electrical and Computer Engineering**

## Overview

Title: Lab 6 - Image Processing

Author: Dominic Sanqui

Date: 12/17/26

Description: The purpose of this lab is to integrate the TFT LCD into the Launchpad via the Serial Peripheral Interface (SPI) communication protocol to display images, text, and color. 

## Components Used
- 1 MSP432 Launchpad
- 1 TI-RSLK MAX
- 1 USB-A to Micro-USB Cable
- User LEDs of the TI MSP432 LaunchPad
- Jumper wires
- TFT LCD (ST7735R)
- Breadboard
- Push buttons
- User LEDs
- Adafruit 1.8" Color TFT LCD Display with microSD Card Breakout - ST7735R - [Product Link](https://www.adafruit.com/product/358)

The `img` folder contains the source images (`cat.jpg` and `pikachu.png`). They were converted to the
`cat` and `pikachu` arrays in the CCS project using `tools/image_to_st7735.py`.

## Analysis and Results

For this lab, the objective is to integrate the Adafruit Color TFT LCD Display or ST7735R with the Launchpad via SPI communication. To demonstrate this functionality, there are 3 steps that must be performed. The first step is to perfrom the procedures section. In this section, the EUSCI_A3 peripheral of the Launchpad is configured in SPI mode. In the SPI mode, the Launchpad is designated as the master device and the ST7735R as the slave device. The Launchpad and St7735R connect to each other using multiple pins but there are specific ones to consider: SCK, MOSI, MISO, and CS. The SCK is the clock signal that synchronizes data transmission between the two devices. MOSI (Master Out Slave in) is a data line where the master device sends data to the slave device. MISO (Master In Slave Out) is a data line where the slave device sends data to the master device. Lastly, CS (Chip Select) is used by the master device to tell the slave device that it has been selected for data operations [1-4].

To verify that the Launchpad and the ST7735R have been integrated correctly, there are several tests that are performed: character test, graphics test, shapes test, and the single cat test. In the character test, several strings are displayed in different sizes on the LCD. To perform this, the LCD screen is filled with black pixels. Then, either pixel coordinates or draw functions are used to draw the strings on the LCD. In the graphics test, the LCD screen is first reset to black and then plot functions are used to draw a cubic and linear graphs on the LCD. Next, the shapes test resets the LCD screen to black and then uses several draw functions to draw different shapes on the LCD screen. 

For the final single cat test, it uses the push buttons to determine what image to display on the LCD screen. Initially, the LCD screen will display the image of a very adorable cat. The cat image was converted to an pixel coordinate array that the Launchpad can send to the LCD to draw. When push button s2 is pressed, this will then display a different version of the cat. In this version, the Launchpad applies grayscale conversion and Sobel edge detection to display a gray image of the cat. Then when s1 is pressed, the original image of the cat is displayed on the LCD. If the Launchpad is able to smoothly change between these images using the push buttons, then the procedure section has been completed and the ST7735R has been successfully integrated into the Launchpad. Unfortunately, there will be no images that can be shown for any of the tasks in this lab.

With the procedure section completed, the next step is to complete Task 6.1. In this task, the code when s1 is pushed has been updated to cycle between the cat and the pikachu image which has also been converted into a pixel array. Additionally, the code when s2 is pushed has been updated to display the edge-detected version of the image that is currently displaying. This means that if the cat image is showing on the LCD, the only edge-detected image that should be displayed on the LCD is the cat. This is done by using the variable uint8_s1_status to track the button presses of s1. Initially, this variable is set to 1. When s1 is pressed, the LCD will display the pikachu image, wait until the user stops pressing s1, then change uint8_s1_status to 0. When s1 is pressed again, the LCD will display the cat image, wait until the user stops pressing s1, then change uint8_s1_status to 1. This allows the LCD to smoothly transition between the images. The instructions suggested the usage of an array that contains both images, but that array is static and it is not possible to update the pointers of array to cycle between the images. To circumvent this issue, it was necessary to program the Launchpad to directly state which image to display. Lastly, the LCD will display the edge-detected image of the currently displayed image whenever s2 is pressed. Using the same uint8_s1_status variable, this reduces complexity and ensures that the button can not be used to cycle between images. After confirming that this works in the lab, this task has been completed.

The final task is 6.2 update only the code for when s2 is pressed twice. After this event occurs, the LCD should display my name and the color green. To do this, an additional variable uint8_s2_status was generated to track how many times s2 has been pressed. Initially, this variable is set to 0. When s1 is pressed the first time, the LCD will display the edge-detected image of the currently displayed image just like in 6.2. When s2 is pressed the second time, it calls the Display_Name_And_Color function to use functions to draw my name and my favorite color green on the LCD. After presenting all three demonstrations to the professor in the lab, this lab has been completed.

## Known Issues or Limitations

The P9.7 pin on the Launchpad is broken which is used by the EUSCI_A3 peripheral that this lab was meant to use. To circumvent this issue, I needed to go to the lab on Monday 12/14 to meet the professor in the lab and program my code on a new Launchpad device. This led to an increase in development time for this lab. Additionally, no figures could be presented in this report as the only way to perform this project is to be in the lab.

## References

[1] J. Hopkins, “I2C vs SPI VS UART – introduction and comparison of their similarities and differences,” Total Phase Blog, https://www.totalphase.com/blog/2021/12/i2c-vs-spi-vs-uart-introduction-and-comparison-similarities-differences/ (accessed Nov. 8, 2026). 

[2] yida, “Uart vs I2C VS SPI – Communication Protocols and uses,” Seed Studio, https://www.seeedstudio.com/blog/2019/09/25/uart-vs-i2c-vs-spi-communication-protocols-and-uses/ (accessed Nov. 8, 2026). 

[3] Technical Reference Manual for TI MSP432 Launchpad
[Product Link](https://web.archive.org/web/20200402132841/http:/www.ti.com/lit/ug/slau356i/slau356i.pdf)

[4] Technical Document for MSP432 
[Product Link](https://www.ti.com/lit/ds/slas826e/slas826e.pdf)
