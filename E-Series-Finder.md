# E-Series Finder

Resistors and capacitors come only in standard values, called the **E-series** (IEC 60063). This tool tells you the closest standard values to the one you need, and how to build it from the parts you have.

## The theory

The standard series spread values evenly on a logarithmic scale, so each step is the same percentage bigger than the last. Each series has more values per decade (a tenfold range) and a tighter typical tolerance:

| Series | Values per decade | Typical tolerance |
| --- | --- | --- |
| E6 | 6 | 20 % |
| E12 | 12 | 10 % |
| E24 | 24 | 5 % |
| E48 | 48 | 2 % |
| E96 | 96 | 1 % |

When the exact value you need is not in a series, you can come close with **one part** (the nearest below or above), or build it from **two parts**: in series (the values add) or in parallel (1 ÷ (1/R1 + 1/R2)).

## Step by step

1. Open the **E-Series Finder** tab.
2. In **Value you need**, type the value, for example `13.7k`.
3. In **Series for combinations**, choose the series of parts you own (E24 for a good kit).
4. Read the table: for each series, the **next value below**, the **nearest**, the **next value above**, and the **error** of the nearest.
5. Read the note under it for the best one- and two-part **combinations**. A `+` means two parts in series and `∥` means two in parallel.

## Worked example

You need **13.7 kΩ**. The nearest E12 value is 15 kΩ (+9.5 %), the nearest E24 value is 13 kΩ (−5.1 %), and **E96 has 13.7 kΩ exactly**. From E24 parts you can make it exactly with **2.7 kΩ + 11 kΩ** in series, or **6.2 kΩ + 7.5 kΩ**.

## Things to watch

- Combinations multiply tolerance, so two 5 % resistors give roughly 5 % overall.
- For a voltage divider or filter, a small error is often fine. Check how sensitive your circuit is before chasing an exact value.

![E-Series Finder tool](images/eser.png)
