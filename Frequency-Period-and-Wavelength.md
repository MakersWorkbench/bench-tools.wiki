# Frequency, Period, and Wavelength

Frequency and period describe the same repeating signal from two sides. Wavelength links frequency to the physical length of a radio wave, which is what sets antenna sizes.

## The theory

- **Period** (T) is the time one cycle takes, in seconds. **Frequency** (f) is how many cycles happen each second, in hertz. They are reciprocals: **T = 1 ÷ f** and **f = 1 ÷ T**. A 1 kHz signal has a period of 1 ms.
- **Wavelength** (λ) is the distance a wave travels during one cycle: **λ = (speed of light × velocity factor) ÷ f**. The speed of light is about 299,792,458 m/s. In free space the **velocity factor** is 1. Signals in cables travel slower (typically 0.66 for solid-polyethylene coax).

Antennas are often built as fractions of a wavelength. A **half-wave** dipole and a **quarter-wave** whip are common.

## Step by step

1. Open the **Freq / Period** tab.
2. In **I know the**, choose **Frequency (Hz)** or **Period (s)**.
3. In **Value**, type it with a prefix, for example `433.92M` or `20u`.
4. Optionally enter a **Velocity factor** (leave it blank for free space).
5. Read **Frequency**, **Period**, **Wavelength**, **Half wave**, and **Quarter wave**.

## Worked example

A 433.92 MHz radio module has a wavelength of **0.691 m** in free space. A quarter-wave antenna is about **17.3 cm**. In practice a real whip is trimmed to about 95 % of that (roughly 16.4 cm) because of end effects, so cut it a little long and trim.

## Things to watch

- A wire antenna in air uses a velocity factor close to 1. The 0.66 figure applies to the cable, not to a bare antenna.
- The result is the free-space wavelength. Nearby metal, a ground plane, and the antenna's insulation shift the ideal length.

![Frequency, Period, and Wavelength tool](images/freq.png)
