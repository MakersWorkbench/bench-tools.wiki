# I²C Address Book

Every device on an I²C bus needs its own address, and conflicts are one of the most common reasons a project does not work. This tool lists the addresses of common chips and helps you decode a scanner's output.

## The theory

An I²C address is a **7-bit** number (0x00 to 0x77 for ordinary devices). Many chips let you change it with a pin or jumper (such as AD0, ADDR, or A0 to A2). Two devices with the same address on one bus will fight, so you need to either change one address, use an **I²C multiplexer** (like the TCA9548A), or put them on separate buses.

The usual way to find a device's address is to run an **I²C scanner** sketch, which prints each address that answers.

## Step by step: find a device

1. Open the **I²C Addresses** tab. The first block is **Find a device**.
2. In **Search**, type part of a name, a type, or an address. For example `BME`, `OLED`, or `0x68`. Leave it blank to list everything.
3. Read the **Address** column and the **Notes**, which mention jumpers and common conflicts.

## Step by step: decode a scan

1. In the second block, **What is at these addresses?**, paste the addresses your scanner printed into **Addresses found**, for example `0x3C 0x68 0x76`.
2. Read the **Could be** column for the likely devices at each address. If two lines share a possible device or address, check for a conflict.

## Worked example

A scan finds `0x3C`, `0x68`, and `0x76`. The tool shows 0x3C is an **SSD1306 or SH1106 OLED**, 0x68 could be an **MPU-6050, DS1307, DS3231, or AMG8833**, and 0x76 is a **BMP280, BME280, or BME680**.

## Things to watch

- The addresses are the usual ones for common breakout boards. Many boards have solder jumpers or use a variant of a chip, so check your board.
- Cheap modules sometimes carry a different chip than the listing says (for example a QMC5883L sold as an HMC5883L). A scan tells you the truth.
- Libraries may expect the address in a different form (7-bit or shifted 8-bit). Check the library's example.

![I²C Address Book tool](images/i2c.png)
