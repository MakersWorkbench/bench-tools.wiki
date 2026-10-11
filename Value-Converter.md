# Value Converter

Electronics values span an enormous range, from picofarads to farads and milliohms to megaohms. **Engineering prefixes** keep the numbers readable, and this tool converts between them.

## The theory

A prefix is a multiplier that steps by **factors of 1000**:

| Prefix | Symbol | Multiplier |
| --- | --- | --- |
| giga | G | 10⁹ |
| mega | M | 10⁶ |
| kilo | k | 10³ |
| (none) | | 1 |
| milli | m | 10⁻³ |
| micro | µ (or u) | 10⁻⁶ |
| nano | n | 10⁻⁹ |
| pico | p | 10⁻¹² |

**Engineering notation** writes a number with a value between 1 and 999 and the matching prefix, for example 4.7 µF instead of 0.0000047 F. Watch the case: a capital **M** is mega (a million) and a lowercase **m** is milli (a thousandth).

## Step by step

1. Open the **Value Converter** tab.
2. In **Value**, type the number. You can use a prefix (`4.7u`, `2.2k`) or a plain number (`0.0000047`).
3. In **Unit**, choose the unit: ohms, farads, henries, volts, amps, watts, hertz, or seconds.
4. Read **Engineering notation**, **Scientific notation**, and the list showing the same value in every prefix.

## Worked example

Type `0.0000047` and choose **Farads**. The tool shows **4.7 µF**, which is also 4700 nF, 4,700,000 pF, and 4.7×10⁻⁶ in scientific notation.

## Things to watch

- A capacitor marked "4u7" means 4.7 µF. The prefix stands in for the decimal point on small parts.
- On a schematic, a plain "R" can stand in for the decimal point on resistors, so "4R7" is 4.7 Ω.

![Value Converter tool](images/conv.png)
