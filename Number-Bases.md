# Number Bases

Computers store numbers as bits, but people read them more easily in other forms. Hexadecimal and binary appear constantly in microcontroller work: register values, memory addresses, I²C addresses, color codes, and bit masks.

## The theory

A number system's **base** is how many digits it uses:

- **Decimal** (base 10): digits 0 to 9.
- **Binary** (base 2): digits 0 and 1. Each digit is one **bit**.
- **Hexadecimal** (base 16): digits 0 to 9 then A to F. One hex digit is exactly **four bits**, so a byte is two hex digits. That tidy fit is why hex is so popular.
- **Octal** (base 8): digits 0 to 7. Less common, still seen in file permissions.

Computers represent negative whole numbers in **two's complement**. If the top bit of a value is 1, it is negative. The same bits mean different numbers depending on how they are read: 0xFF is **255** as an unsigned byte but **−1** as a signed 8-bit number.

## Step by step

1. Open the **Number Bases** tab.
2. In **Number is in**, choose the base of the number you are typing: decimal, hexadecimal, binary, or octal.
3. In **Value**, type the number. Spaces and underscores are ignored, and a leading `0x` or `0b` is fine.
4. Read the value in all four bases, the number of bits and bytes needed, the signed interpretations, and the ASCII character where it applies.

## Worked example

Type `FF` as hexadecimal: decimal **255**, binary **1111 1111**, octal **377**, needs 8 bits (1 byte), and reads as **−1** as a signed 8-bit number. Type `65` as decimal: hex **0x41**, binary **0100 0001**, and the ASCII character **A**.

## Things to watch

- Numbers up to 64 bits are supported.
- A signed reading only makes sense if you know the width. The same bits are a different number in 8, 16, or 32 bits.
- An I²C address like 0x3C is a 7-bit value. Some libraries shift it left one bit (giving 0x78), so check what yours expects.

![Number Bases tool](images/base.png)
