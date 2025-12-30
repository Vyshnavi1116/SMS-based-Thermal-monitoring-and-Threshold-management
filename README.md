📡 SMS Based Thermal Monitoring and Threshold Management

This project implements a temperature monitoring and alert system using LPC2148 (ARM7), LM35 temperature sensor, GSM module (M660A), EEPROM, RTC, LCD, 4×4 keypad, and buzzer.
The system continuously monitors temperature, compares it with a user-defined threshold, and sends an SMS alert when the limit is exceeded.

🧩 Project Overview

Temperature is measured using LM35 sensor

Temperature value is displayed on a 16×2 LCD (8-bit mode)

User sets threshold using 4×4 keypad

Threshold value is stored permanently in EEPROM

On-chip RTC provides date and time stamping

When temperature exceeds threshold:

Buzzer is activated

SMS alert is sent via GSM module

System continues monitoring in real time

🛠️ Major Hardware Components

LPC2148 ARM7 Microcontroller

LM35 Temperature Sensor

GSM Module (M660A)

16×2 LCD (8-bit)

4×4 Matrix Keypad

External EEPROM (I²C – 24Cxx series)

Buzzer

RTC battery backup

Power supply and interfacing circuitry

🌡️ LM35 Temperature Sensor (Brief)

LM35 is a precision analog temperature sensor whose output is 10 mV/°C.
In this project it:

senses surrounding temperature

outputs analog voltage to ADC of LPC2148

controller converts ADC reading to °C

value is compared with stored threshold

SMS alert is sent if temperature exceeds limit

⌨️ 4×4 Keypad (Role)

The keypad is used to:

enter/modify threshold temperature

navigate menu options

acknowledge or reset alarm

optionally enter phone numbers

Values entered are saved into EEPROM for permanent storage.

🖥️ 16×2 LCD in 8-bit Mode

LCD displays:

current temperature

threshold value

alert messages (TEMP HIGH, SMS SENT)

system status

Important LCD Commands Used

0x38 → 8-bit mode, 2 lines

0x0C → Display ON, cursor OFF

0x01 → Clear display

0x80 → First line position

0xC0 → Second line position

📡 GSM Module (M660A)

The GSM module is used for sending SMS alerts when temperature exceeds the threshold.

Important AT Commands Used
Command	Purpose
AT	Test communication
ATE0	Echo off
AT+CMGF=1	Select text mode
AT+CNMI=2,1,0,0,0	Enable new SMS indication
AT+CMGS="number"	Send SMS to mobile
CTRL+Z	End message and send
💾 Role of EEPROM

EEPROM is used to store data permanently, even after power-off.

Stores:

user-defined threshold temperature

phone number (if implemented)

configuration data

Important EEPROM Operations

START / STOP condition

Device addressing

Byte write / Page write

Random read / Sequential read

ACK / NACK handling

⏰ On-Chip RTC (Real Time Clock)

RTC is used to:

keep real-time clock and calendar

timestamp alerts and events

retain time even during power loss via battery backup

🔔 Buzzer (Role)

The buzzer provides audio alert when:

temperature crosses threshold

fault or warning condition occurs

It is driven using a transistor driver from LPC2148 GPIO pin.

🧮 Working Principle (Flow)

Read temperature from LM35 via ADC

Display temperature on LCD

Read threshold value from EEPROM

Compare temperature with threshold

If temperature > threshold

activate buzzer

send SMS alert using GSM

Update RTC based timestamp

Continue monitoring

🚀 Applications

Industrial temperature monitoring

Server room monitoring

Food storage and cold chain

Greenhouse automation

Home and lab safety systems

✅ Future Enhancements

Android app interface

Cloud logging / IoT integration

Multiple sensor nodes

Automatic cooling control relay
