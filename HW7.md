
[IMU video from 2022](https://youtu.be/b-GtperFmIY)

Previous videos using a different IMU, but the same idea behind them:  
[IMU video from 2020](https://youtu.be/to7Ir_EsIUE)  

[IMU video from 2021](https://youtu.be/5K3-SXBroUw)  

An IMU, or inertial measurement unit, is a sensor that is used to calculate position, velocity, or acceleration. Modern IMUs are [MEMS devices](https://en.wikipedia.org/wiki/Microelectromechanical_systems), with built in analog to digital converters, and their own dedicated microcontroller to control and process the data ([example from Digikey](https://www.digikey.com/en/articles/techzone/2018/jan/apply-sensor-fusion-to-accelerometers-and-gyroscopes?utm_medium=email&utm_source=evn&utm_campaign=30701_EVN1806A&utm_content=LearnMore2_US&utm_cid=5340605&WT.v_sub=1002993&WT.mc_id=em_EVN1806A.US.Send&WT.z_email=30701_EVN1806A0B0US_LearnMore2&mkt_tok=eyJpIjoiTUROaFlqSTFZVGhsWXpjeSIsInQiOiJsMlg3UFZJTjlNd1BiYnZCNkozQjhLckxuZFBBRFZocGI5cUtLUHQ2a0x3clwvTmRLa2xlRmxTV2tKRzRjbVRZSVQ1VmhnTCtMOHJROG9DdnEyODlxUHhvQzVzYWNneXg4Tk5OUTNwNUxBV0wyMWVkd0Mybzl3SFlsRzFkcnFyTDEifQ%3D%3D)).  

Common IMUs combine accelerometers, gyroscopes, magnetometers, and altimeters. Often they come packaged together in a single chip (although altimeters are still new and less common). The sensors typically communicate over I2C or SPI.  

We will use the [MPU6050](https://invensense.tdk.com/wp-content/uploads/2015/02/MPU-6000-Datasheet1.pdf) accelerometer and gyroscope chip made by Invensense, soldered onto a breakout board by [Stmedu](https://www.amazon.com/MPU-6050-Accelerometer-Three-Axis-Arduino-Quadcopter/dp/B07PY38BCB) or similar. This IMU is an old model, but somehow still available during the chip shortage (and suspiciously inexpensive, maybe a knockoff or out of spec?)    

This chip measures acceleration (accelerometer) and angular velocity (gyroscopic) data about the X, Y, and Z axes with 16 bit resolution, with a variety of sensitivities. It contains a temperature sensor so that it can self correct for temperature effects, and we can also access the temperature data as a 16 bit number.  

The MPU6050 can communicate over I2C (and a related chip, the MPU6000, over SPI). We will use I2C to reduce the number of pins used from the PIC.  

Stemedu has made it easy to hook up the chip. Connect 3.3V to VCC, GND to GND, SDA1 to SDA, and SCL1 to SCL. The 10k pull up resistors are built onto the breakout board, so you don't have to add them. The PCB sets the 7 bit address of the chip to 0b1101000 (0x68).  

A library to communicate with the MPU6050: [example code](https://github.com/ndm736/ME433_2023/tree/main/mpu6050).  

The IMU has a register called WHO_AM_I, which contains the constant value hex 68. After initializing I2C, read from WHO_AM_I and check that you get the right value back, this will check that your I2C bus is working and the chip is plugged in and ready to communicate. If you don't get the right value back, go into an infinite loop and turn on your LED so that you know you need a power reset.  

Write to several registers to initialize the chip. Once initialized, you can read from the data registers to figure out the acceleration, angular velocity, and temperature of the chip.  

The first challenge is to figure out which registers to write to to initialize the chip. This chip has many cool features, but we just want the bare bones ability to read the three acceleration, three angular velocity, and temperature data at any time. Out of the dozen registers, we only need to change three.  

To turn on the chip, write to the PWR_MGMT register.  

To turn on the accelerometer, write to the ACCEL_CONFIG register. Set the sensitivity to plus minus 2g.  

To turn on the gyroscope, write to the GYRO_CONFIG register. Set the sensitivity to plus minus 2000 dps.    

Write a burst_read_I2C1() function to read out sequential data registers, containing all the acceleration, gyroscope, and temperature data.  

The burst_read_I2C1() function works just like reading from the IO pin expander, except the i2c_master_recv() function should be in a for loop, length times. After every recv, do a i2c_master_ack(0), to let the chip know you want to continue to read. The very last read should use a i2c_master_ack(1), to let the chip know you are finally done reading.  

The burst_read_I2C1() returns a unsigned char array. The next step is to reconstruct the signed short values by shifting the high bytes and ORing them with the low bytes.  

Many I2C chips allow you to read data out like this, as long as the registers you need are sequential.  

With a 2g sensitivity and Z facing up, the Z acceleration value should be about -16383, and the X and Y acceleration values should be about 0. When not moving, the X Y and Z gyro values should be about 0. The temperature value should increase if you touch the chip to warm it up. All of the values should fluctuate a little, and have some slight bias.  

The example code reads all the raw data when the newline character is sent over UART. The data is returned in a line of text that starts with an index, and the index counts down to one.  

Also in the sample code is a python file that opens the serial port, sends a newline, collects the data as it is returned, and then plots it.  

Your assignment is to get this sample code to work.  

 upload your code to a folder called HW7 in your repo, and make a short video showing what you code does, ideally plotting the data in python. Upload your video to Canvas with a link to your repo.  

Keep your circuit together, we will use it next week with an LCD display.  