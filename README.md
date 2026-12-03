<div align="center">

# CO2 Monitor

**NDIR CO2 Sensing for Two Rooms, Built to Fail Visibly**

[![Hardware: CERN-OHL-S v2](https://img.shields.io/badge/Hardware-CERN--OHL--S%20v2-orange.svg)](LICENSE-HARDWARE)
[![Code: MIT](https://img.shields.io/badge/Code-MIT-blue.svg)](LICENSE-CODE)
[![Docs: CC BY 4.0](https://img.shields.io/badge/Docs-CC%20BY%204.0-lightgrey.svg)](LICENSE)
[![Status](https://img.shields.io/badge/Status-Closed%3A%20bedroom%20node%20in%20service%2C%20family%20room%20follow--on-green.svg)](#status)
[![Sponsor](https://img.shields.io/badge/Sponsor-%E2%9D%A4-EA4AAA.svg?logo=githubsponsors&logoColor=white)](https://github.com/sponsors/wkcollis1-eng)

</div>

Two CO2 nodes, one in a bedroom and one in a family room. Each pairs an **Adafruit
SCD30** (PID 4867, a Sensirion NDIR sensor) with a **Seeed XIAO ESP32-C3** on a
small carrier board, inside a **Hammond 1551V4** enclosure. They run **ESPHome**
and report to **Home Assistant**. The bedroom node is built and has run since
2026-10-27; the family-room node is not built, and is left as follow-on work.

All behaviour lives in one file, [`esphome/co2-node-common.yaml`](esphome/co2-node-common.yaml).
Each node file holds nothing but its name and its own API key.

<p align="center">
  <img src="hardware/as-built/closed-top.jpg" width="35%" alt="The bedroom node closed: a black vented box about 80 mm square">
  <img src="hardware/as-built/open-scd30-side.jpg" width="62%" alt="The bedroom node with the cover off: the SCD30 breakout and the carrier board side by side on the base">
</p>

*The bedroom node as built: closed on 2026-11-01, and open on 2026-10-27, just
after its USB flash to firmware 1.1 [M: photo EXIF]. More photos are under
[As built](#as-built), and 36 days of data are under
[Field results](#field-results-36-days).*

---

## The problem this is built for

> It is 03:00 in a closed bedroom. The SCD30's cable worked loose an hour ago.
> Nobody is awake to notice, and nobody is coming to fix it tonight.

A CO2 sensor that has stopped answering is dangerous in one specific way: Home
Assistant keeps showing the last good number, and a flat, healthy-looking reading
is exactly what a dead sensor looks like. The acceptance test is **what the node
reports at that moment**, not whether it is online. The firmware is built around
three such moments, named in the header of the common file:

1. **Every boot.** ESPHome 2026.9.1 turns the SCD30's automatic self-calibration
   (ASC) **on** by default and writes that setting to the sensor at every boot
   [S: ESPHome 2026.9.1 source, `scd30/sensor.py:65`, `scd30/scd30.cpp:91`]. ASC
   assumes the sensor regularly sees fresh outdoor air. A closed room in a house
   with no HRV or ERV never does, so ASC would walk the baseline upward where
   nobody would see it. It is turned off explicitly.
2. **Power-up.** The SCD30's first reading after power-up is 0 ppm
   [S: `docs/adafruit-scd30.pdf` p10, p16], and ESPHome passes it through. A
   filter drops it. 0 ppm is not a possible indoor value, so dropping every 0
   costs nothing.
3. **The sensor stops answering.** After 240 s with no reading, the CO2 entity
   goes **unknown** and **CO2 Sensor Fault** turns on. After 900 s the node
   reboots to re-run the sensor setup, **at most three times in a row**. The
   counter survives the reboot, so a dead cable cannot turn into a reboot loop that
   hides it. After the third reboot the node stays up and keeps reporting the fault.
   (1.4: CO2 (2 s) goes unknown at 240 s; CO2, the 1-minute mean, and the SCD30
   temperature and humidity follow at the end of their minute, by 330 s.)

## Status

| | |
|---|---|
| Firmware | **Rev 1.4-draft**, 2026-10-27 (1.0-draft 2026-10-18). On the bedroom node since 2026-10-27 18:13. The project closed on 2026-12-02 with the label unchanged, because "1.4-draft" is the string in the running binary [M: `fw_version`] |
| Compile | Bedroom node, firmware 1.4: compiled on **ESPHome 2026.10.0** with 0 compiler warnings and 0 errors [M: build log, 2026-10-27; config_hash `0x664528e8`]; a deliberately broken lambda fails the same build, so the compile gate can fail. 1.0: both nodes on ESPHome 2026.9.1, 0 warnings, 0 errors [M: build logs, 2026-10-18; config_hash `0xa7e479a5` bedroom, `0xc9ec59d4` family room]. ESPHome's own advisory that an OTA password costs about 3.5 KB of flash prints for both, and is accepted. Rebuilt from the same file on **ESPHome 2026.10.2** and flashed over the air on 2026-11-02, with the same config_hash [M: HA version entity, built 2026-11-02 19:08:45 −0500; reset reason "Reboot request from esphome.ota"]. That build's log was not read, so its warning count is not known |
| Watchdog | Host-simulated: the clean config passes all 224 checks, and each of the 11 injected faults is caught [M: `harness/faults.py`, 2026-10-27, firmware 1.4; 35 checks and 5 faults on 2026-10-18]. See [The watchdog harness](#the-watchdog-harness) for what that does and does not prove. On the device: SCD30 unplugged on 2026-10-27, firmware 1.1. The node logged the fault at 259 s, HA showed CO2 unknown and the fault on, and the LED strobed [M]. Not repeated on 1.4. The 900 s recovery reboot, and the strobe stopping at the next good reading, have not been seen on the device. The project closed on 2026-12-02 without repeating the test: in 868 h on 1.4 the fault path never fired [M], so it is unproven on the device |
| Deployment | Bedroom node: in Home Assistant since 2026-10-27, firmware 1.4 [M: config_hash `0x664528e8`; ESPHome 2026.10.0, 0 warnings; ESPHome 2026.10.2 from 2026-11-02]. On a dresser about 10 ft from the bed [Bill]; 868.37 h to 2026-12-02 with one reset, the 2026-11-02 reflash [M]. Family-room node: not built, left as follow-on work |
| Hardware | **No new PCB.** The carrier is an existing ESP32-C3 sensor-node board. The KiCad file here is that board, unchanged, with the SCD30 and the enclosure placed on it for a 3D fit check |

## Field results: 36 days

The bedroom node ran from 2026-10-27 18:14 EDT to 2026-12-02 21:36 EST on
firmware 1.4: 868.37 h and 36 nights [M: InfluxDB, read 2026-12-02]. That is one
node in one room from late October into December, with outdoor temperatures from
21.3 to 74.1 °F [M: n = 3,394]. The first five nights were published first. They
turned out to be the high end of the run, not typical of it: see
[The room](#the-room). Their chart is kept here.

![Bedroom CO2 over five nights, between 875 and 1,314 ppm: high overnight, lower by day, with a 39 h span and no furnace cycle around the highest reading](hardware/as-built/co2-first-five-days.png)

*The first five nights. UBA: 1,000 ppm is the line to open a window, and 2,000 ppm is unacceptable
[S: Umweltbundesamt, "Leitwerte für Kohlendioxid in der Innenraumluft" (2008),
table; not in this repository]. DTU: above 1,150 ppm in a bedroom, sleep quality
is adversely affected [S: DTU news, May 2023, "Ventilate your bedroom at night";
not in this repository].*

### Conclusions

1. **The node is reliable on the healthy path.** It ran 868.37 h with one reset,
   a deliberate reflash, and CO2 Sensor Fault never came on [M]. It rode through an
   8.5 h router outage with its uptime unbroken [M]. The fault path never fired, and
   the project closed without bench-testing it, so on firmware 1.4 it is **unproven
   on the device**: see Watchdog under [Status](#status).
2. **The room runs elevated, not extreme.** The mean was 928 ppm. A third of the
   minutes were above 1,000 ppm, a tenth above 1,150, and none above 1,500
   [D: n = 51,587; see The room]. The first five nights averaged 1,074 ppm, against
   907 ppm for the rest of the run [M]. Nights with one sleeper ran 230 ppm below
   nights with two, p = 0.0001 [D: n = 4 and 29, 23:30 to 02:10; a comparison
   chosen after looking]. Yet the two-sleeper nights' 23:00 to 06:00 means alone
   spread over 494 ppm [M].
3. **The furnace lowers bedroom CO2, shown out of sample.** A prediction was
   registered before November's furnace record was compared with CO2, and it hit:
   a cycle moved CO2 14.6 ppm lower than clear time at the same hour of day,
   p < 0.0001 [D: 217 cycles, 1,246 windows]. The furnace does not set the night's
   level.
4. **The calibration held.** The house stood empty for two nights in
   mid-November. The bedroom decayed toward 452 ppm, 26 to 28 ppm above the 426 ppm
   FRC reference and inside the sensor's ±43 ppm at that level [D]. So there is no
   drift beyond the sensor's accuracy three weeks after the FRC, though that does
   not prove there is none.
5. **Cooking is not shown to move the bedroom.** Evening oven and hood use, read
   off the kitchen circuit that carries them, did not move the bedroom beyond its
   ordinary evening fall [D: n = 25, p = 0.27]. A pattern found after looking is
   kept as a hypothesis: the hood lowers the bedroom, and the oven run without the
   hood raises it.
6. **No firmware or configuration change follows from this.**

### The node

| Check | Result |
|---|---|
| Resets | 1: the reflash to ESPHome 2026.10.2 on 2026-11-02 at 19:09 EST, with the same config_hash [M]. After it, uptime ran to 2,600,823 s with no drop [M] |
| Fault | CO2 Sensor Fault never on, and CO2 Stale Reboots stayed 0 [M: recorder] |
| Offline | 14 spells with Node Status off. In 13 the node's uptime ran straight through, so Home Assistant or the network dropped, not the node; the 14th was the reflash [M]. The longest was a router outage: 511.5 min with no rows [M] |
| CO2 (2 s) rows | 1,529,535 of 1,563,070 expected, 97.9 % [D: 868.37 h × 1,800 per h]. A lower bound: HA records only changes, so a repeated reading leaves no row |
| CO2 as a mean | First five nights: CO2 matches the mean of the previous 60 s of CO2 (2 s), with error sd 0.09 ppm and largest error 1.08 ppm [D: n = 1,336]. Not repeated |
| Reading noise | First five nights: 1.04 ppm from one 2 s reading to the next [D: sd of the differences / √2, n = 198,250]. A floor, not the accuracy. Not repeated |
| WiFi | −41 to −19 dBm, median −30 [M: forward-filled on a 60 s grid, n = 49,719] |
| Free heap | Median by quarter of the run: 203,604, 203,688, 203,664, 203,692 B [M: forward-filled, n = 33,516]. No leak visible over 36 days |
| Loop time | Median 24 ms in every quarter, maximum 281 ms [M: n = 33,136] |
| SCD30 temperature | First five nights: 9.54 °F above the upstairs thermostat, sd 0.35 [D: n = 1,219]. The thermostat is not in the bedroom, so this shows the offset is steady, not how large it is. Not repeated |

### The room

One-minute means, n = 51,587 [M]: 433.2 to 1,493.4 ppm, mean 928.4, median 946.7.
Above 1,000 ppm: 17,329 minutes, 33.6 % [D]. Above 1,150 ppm: 5,136, 10.0 % [D].
Above 1,500 ppm: 0. Accuracy is ±60 ppm at 1,000 and ±65 ppm at 1,150 [D: see
below], so a minute within that distance of a line cannot be placed on either side.

| Seven days from | Minutes | Mean, ppm | Lowest | Highest |
|---|---|---|---|---|
| Oct 27 | 9,041 | 1,083.3 | 760.9 | 1,493.4 |
| Nov 3 | 10,076 | 844.4 | 494.1 | 1,182.5 |
| Nov 10 | 10,081 | 805.8 | 433.2 | 1,135.6 |
| Nov 17 | 10,081 | 992.2 | 478.3 | 1,473.0 |
| Nov 24 | 9,570 | 942.9 | 617.7 | 1,443.7 |
| Dec 1 (2 days) | 2,738 | 890.6 | 767.7 | 1,035.4 |

[M: room.py, 1-min means.] The Nov 10 week holds the two empty-house nights.

Nights, 23:00 to 06:00: 35 of 36 had at least 90 % of their minutes. The missing one
is the router outage [M]. Their means ran from 455.4 to 1,324.6 ppm, median 1,038.1
[M]. 18 were above 1,000 ppm, 4 above 1,150, and 7 below 900, two of those the
empty-house nights [M]. The occupied nights alone ran from 830.9 to 1,324.6 ppm [M].

Two adults slept in the room on the first five nights, with the door open [Bill].
On four nights in early November one person slept there, with the door open; on
the other occupied nights, two [Bill, 2026-12-02]. A prediction written on
2026-10-28 from the first night held: one sleeper would level off at 700 to
900 ppm. Over 23:30 to 02:10, the window the first night's 1,172 ppm was read over,
the four nights read 782.7 to 875.7 ppm [M]. Two cautions. None of the four
levelled off: each rose through the night, by 65 to 277 ppm from the 23:00 hour to
the 05:00 hour [D]. And on 23:00 to 06:00 means one of them, at 916.7 ppm, is
outside the band [M].

Head count moves the night, but it does not set it. Over the same window the
one-sleeper nights averaged 824.8 ppm, against 1,054.8 for the 29 two-sleeper
nights, p = 0.0001 [D: one-sided permutation, 20,000; a comparison chosen after the
data was seen]. Yet two two-sleeper nights read lower than the highest one-sleeper
night [M], and both ends of the 494 ppm between the lowest and highest occupied
nights are two-sleeper nights [D: 1,324.6 − 830.9]. Furnace minutes and outdoor
temperature do not explain that spread either: see [The furnace](#the-furnace).

### The furnace

**The first five days.** A cycle moved CO2 a median 13.3 ppm lower than clear time
in the 25 min from its start. Holding time of day constant left that at p = 0.054
within 2 h blocks [D: 25 cycles, 196 windows, 20,000 permutations]. So the effect
was possible but not shown. One morning fell with no cycle at all [M: Oct 30], so
the furnace is not needed for the morning fall. The morning-by-morning detail is in
this file's git history.

**The registered test.** Before November's furnace record was compared with CO2,
the same test was fixed for 2026-11-01 13:52Z to 2026-12-02 12:00Z [I: written down
on 2026-12-02]:

- A cycle is an off-to-on edge of the furnace's running sensor. Its change is
  CO2 25 min after the start, minus CO2 at the start, using 1-minute means.
- Clear windows are non-overlapping 25 min windows. The furnace is off through each
  window and for the 25 min before it.
- The statistic is the median change for cycles minus the median for clear windows.
  It is tested one-sided, shuffling only within 2 h blocks of the day,
  20,000 times.
- The prediction: p < 0.05, and a difference between −5 and −25 ppm.

**It hit.** 217 cycles against 1,246 clear windows. The median change was −11.8 ppm
for cycles and +2.8 ppm for clear windows. The difference is −14.6 ppm, inside the
band, and p < 0.0001, with 0 of 20,000 shuffles as extreme [D]. Cycles had a median
length of 9.6 min, ranging from 4.3 to 45.4 [M].

| Block | Cycles | Median, ppm | Clear windows | Median, ppm |
|---|---|---|---|---|
| 00-02 | 7 | −11.3 | 131 | +4.0 |
| 02-04 | 13 | −50.7 | 113 | +2.8 |
| 04-06 | 36 | −29.2 | 71 | +5.1 |
| 06-08 | 35 | −13.1 | 48 | +3.0 |
| 08-10 | 19 | −22.5 | 96 | +1.6 |
| 10-12 | 15 | −3.6 | 115 | −3.1 |
| 12-14 | 12 | −15.3 | 119 | −9.0 |
| 14-16 | 9 | −11.6 | 122 | +3.4 |
| 16-18 | 16 | −31.5 | 116 | +0.6 |
| 18-20 | 18 | −0.1 | 107 | +4.6 |
| 20-22 | 30 | +27.6 | 79 | +13.4 |
| 22-24 | 7 | −9.4 | 129 | +10.4 |

[D: 25 min change from the cycle or window start, local time.] Two checks run after
the result treat larger units as independent, which is fairer than treating windows
as independent:

- By day and 2 h block, 89 of 132 cells were negative, sign test p = 7.7 × 10⁻⁵ [D].
- By day, 24 of 26 were negative, p = 1.05 × 10⁻⁵ [D].

The 20:00 block runs the other way. Blower mixing predicts that if, in the evening,
the bedroom sits below the rest of the house [I: falsified if the family-room node
reads below the bedroom at that hour].

**It does not set the night's level.** Across 35 nights, night-mean CO2 against
furnace minutes gives Spearman rho = −0.27, permutation p = 0.11. With the two
empty-house nights out it is −0.13, p = 0.46 [D]. Against outdoor temperature it is
+0.10, p = 0.56, and −0.02, p = 0.89 [D]. Furnace minutes follow outdoor
temperature closely, rho = −0.78, p < 0.0001 [D], so this data cannot separate the
two anyway. Each cycle pulls the bedroom down a little, but something else sets the
night.

The mechanism is still a model [I]: the blower mixes the bedroom with the rest of
the house, or the house takes in more outdoor air while the furnace runs. The
family-room node would separate them, because mixing pulls the two rooms together
during a cycle [I: falsified if the gap between them holds through cycles].

### The empty house

For two nights in mid-November the house was empty [Bill]. With nobody breathing
in it, bedroom CO2 fell along an exponential toward a floor. The fit is
C(t) = Ca + A·e^(−λt), from four start times 2 h apart on the first afternoon up to
the household's return [D: n = 2,520 to 2,880 one-minute means over 42 to 48 h]:

| Fit start | λ, per h | Time constant, h | Ca, ppm | rms, ppm |
|---|---|---|---|---|
| +0 h | 0.0995 | 10.1 | 451.8 | 6.2 |
| +2 h | 0.1055 | 9.5 | 453.6 | 5.7 |
| +4 h | 0.1060 | 9.4 | 453.7 | 5.8 |
| +6 h | 0.1040 | 9.6 | 453.2 | 5.8 |

[D: λ on a grid, Ca and A by least squares.] Forcing Ca to 426 ppm fits worse: rms
is 10.0 to 12.3 ppm, and λ drifts with the start time, from 0.072 to 0.059 per h
[D]. The last 12 h before the return averaged 456.0 ppm, with a range of 433.2 to
471.0 [M: n = 720].

![Bedroom CO2 with the house empty: one-minute means fall from about 730 ppm along an exponential toward a floor near 452 ppm over 48 h, inside the sensor's accuracy band around 426 ppm; a fit with the floor forced to 426 ppm misses the tail](hardware/as-built/co2-empty-house-decay.png)

*The +0 h fit from the table, and the same fit with Ca forced to 426 ppm [D]. The
shaded band is the sensor's ±43 ppm accuracy around the 426 ppm FRC reference [D].
The lowest minute, 433.2 ppm, is marked [M]. The axis counts hours from the first
fit start.*

- **The calibration.** Ca, at 452 to 454 ppm, is 26 to 28 ppm above the 426 ppm FRC
  reference. The sensor's accuracy at that level is ±43 ppm [D: 30 ppm + 3 % of
  426]. So three weeks after the FRC there is no drift beyond the sensor's
  accuracy. That cannot separate a small drift from outdoor air above 426 ppm that
  weekend. The lowest minute, 433.2 ppm, bounds the node at no more than about 7 ppm
  high there, if outdoor air was at least 426 ppm [D on I].
- **The air change rate.** If the house mixes well, λ is its air change rate: about
  0.10 per hour, a time constant near 10 h, a half-life near 7 h [I: one weekend, one
  weather; falsified by a tracer or blower-door rate that disagrees]. This is why
  ASC had to be off. No occupied night averaged below 830 ppm [M], so the room never
  sees the fresh air ASC assumes.

### Cooking

The house has a GE Profile gas range with a hood ducted outdoors [Bill]. SEM Counter #1, the
kitchen circuit the range and hood share, shows three levels [Bill, 2026-12-02;
levels M]:

- about 140 W: the hood fan
- about 420 W: the oven's igniter, on while the bake burner burns
- about 540 W: both

The stovetop's spark ignition leaves no trace, so a stovetop meal without the hood
is invisible here.

On 25 of 34 evenings the circuit ran a cooking episode: 14 with the oven, 11 with
the hood alone [M]. The two empty-house days are excluded. The table compares bedroom
CO2 from the start of each episode to 30 min after it ended against the same clock
span on other evenings [D: two-sided, 20,000 random pairings]:

| Evenings | n | Median change, ppm | Same span, other evenings, ppm | p |
|---|---|---|---|---|
| All with cooking | 25 | −58.0 | −41.6 | 0.27 |
| Oven | 14 | −42.9 | −44.4 | 0.93 |
| Hood only | 11 | −65.5 | −35.9 | 0.12 |

Cooking is not shown to move the bedroom. The comparison column matters: the
bedroom falls in the early evening whether anyone cooks or not, and this data
cannot say why. Nor does cooking set the night. Night-mean CO2 against oven minutes
gives rho = +0.18, p = 0.31, and against hood minutes +0.10, p = 0.57 [D: n = 32].

One pattern came out after looking, so it is a hypothesis, not a result. The
evening change falls with hood minutes, rho = −0.42, p = 0.040, and rises with oven
minutes run without the hood, rho = +0.38, p = 0.060 [D: n = 25, about nine tests
deep]. The two largest rises of the run, +417 and +240 ppm, came on the two evenings
with the most oven time without the hood, 70 and 30 min [M]. The second evening
holds the run's highest minute, 1,493.4 ppm [M]. Unvented combustion and a hood
that exhausts outdoors predict that direction [I: falsified if, over the coming
winter, evenings with 30 min or more of oven without the hood rise no more than
other evenings]. Two evenings cannot carry it. There were no guests on either
evening [Bill], so extra people do not explain the two rises.

An earlier proxy, the kitchen lights coming on, showed nothing
[D: n = 26, p = 0.26 to 0.78].

### What this does not establish

- **The absolute level, beyond ±43 ppm.** The empty-house decay agrees with the FRC
  to within the sensor's accuracy. No second instrument has checked the node [M].
  Accuracy is ±(30 ppm + 3 %) [S: SCD30 Interface Description v1.0-D1, p1], or
  ±60 ppm at 1,000 and ±65 ppm at 1,150 [D].
- **The differences between occupied nights.** They span 494 ppm, and both ends
  are two-sleeper nights. One sleeper lowers a night, but neither head count, the
  furnace nor outdoor temperature explains the spread. The door's state is known
  only for the first five nights and the four one-sleeper nights [Bill].
- **The air at the bed.** The node sits on a dresser about 10 ft from the bed
  [Bill]. These are readings at one point in the room, not in the breathing zone.
- **The rest of the house.** Whether the bedroom is worse than other rooms, and
  how the furnace moves bedroom CO2, both need the family-room node. It is left as
  follow-on work.
- **The fault path on the device.** In 868 h it never fired, and the project
  closed without bench-testing it.
- **Cooking's effect.** It is not shown, and one hypothesis is open.
- **January.** The run reached 21.3 °F outdoors [M]. Deep winter, with the furnace
  running far more, has not been seen.

## Repository layout

```
esphome/    Node firmware: co2-node-common.yaml plus one thin file per node
harness/    Host-side simulation of the watchdog lambdas, and its fault injector
hardware/   KiCad 10 board (fit-check model) and footprint library
  CO2 Monitor_*.png   The two 3D renders in Fit in the enclosure
  as-built/           Photographs of the bedroom node, and the two field-results charts
  3d/                 Vendor 3D models: SCD30, XIAO ESP32-C3, USB-C plug
  adafruit-scd30/     Adafruit's EAGLE files for the SCD30 breakout, with their licence
  Seeed_XIAO_ESP32C3/ KiCad redraw of the XIAO's schematic, for net checking
docs/       Vendor primary sources: Hammond drawing, Sensirion and Adafruit
            SCD30 documents, Seeed XIAO schematic
```

## Hardware

| | |
|---|---|
| Carrier | 23.0 × 38.0 mm, 2-layer, 1.6 mm [M: the board file] |
| MCU | Seeed XIAO ESP32-C3 |
| Sensor | Adafruit SCD30 breakout (PID 4867), I2C address `0x61`. The only device on the bus |
| I2C | SDA GPIO6 (D4), SCL GPIO7 (D5), **50 kHz** [S: `docs/adafruit-scd30.pdf` p15-16] |
| Status LED | GPIO20 (D7), the carrier's green LED. From 1.1 it is the fault light: a 5 Hz strobe on CO2 Sensor Fault, dark otherwise. The vent slots let it show |
| Antenna | Seeed FPC antenna on the XIAO's u.FL socket, marked "XIAO FPC Antenna A-01" [M: photo] |
| Enclosure | Hammond 1551V4, 80 × 80 × 20.3 mm ABS [S: `docs/1551V4BK.pdf`] |

### PH1: sensor header

The SCD30 is cabled from its STEMMA QT socket to PH1, a 1x04 right-angle header.
No header is soldered to the SCD30.

| PH1 pad | Signal | QT wire |
|---|---|---|
| 1 | GND | black |
| 2 | +3V3 | red |
| 3 | SDA | blue |
| 4 | SCL | yellow |

> **Pad 2 is the square pad, not pad 1.** Count from the square pad and you will
> put 3V3 on the wrong wire. Place each wire by colour.

**Feed the breakout from 3V3, never 5 V.** The breakout's 10K SDA and SCL
pull-ups go to VIN [S: `hardware/adafruit-scd30/Adafruit SCD30.brd` netlist], so
VIN sets the high level that the XIAO's 3.3 V pins see on the bus.

### Fit in the enclosure

The 1551V4 is 15.30 mm deep inside, floor to cover [S: Hammond drawing, Section
A-A]. Both boards sit on standoffs on the enclosure floor, not on its bosses.
Figures marked [D] are arithmetic on dimensions measured from the vendor STEP
models:

- **The SCD30 is the tight part.** On 6 mm standoffs it clears the cover by
  0.735 mm nominal [D]. The sensor's height tolerance is ±0.70 mm [S: Sensirion
  SCD30 datasheet, Table 6], and the cover's moulded lettering stands 0.20 mm
  [M: cover STEP], so the worst case is a clash under the lettering. On 5 mm
  standoffs the worst case is 1.035 mm to the cover, or 0.835 mm under the
  lettering [D: 1.035 − 0.20]. On the 3 mm used in the build it is 3.035 mm, or
  2.835 mm under the lettering [D: 1.035 + 2; 3.035 − 0.20].
- **The carrier** on 6 mm standoffs: a XIAO soldered in on pin headers leaves
  0.95 mm [D], and on 3 mm it leaves 3.95 mm [D: 0.95 + 3]. A socketed XIAO does
  not fit on either. The mounting screw under the XIAO has to go in before the
  XIAO does.
- The floor has a 1.0 mm recess at its centre, ±7.53 mm [M: base STEP]. Keep
  standoffs off it.

**As built:** the cover closes over both boards [M: photos below], on 3 mm standoffs
with the XIAO on a 2.5 mm pin header [Bill]. That shows the stack fits. The 3 mm
clearances above are calculated, not measured. The USB cable leaves through a notch at a corner of the vent slots, which
the model does not show.

![Fit-check model, cover off](hardware/CO2%20Monitor_OPEN.png)
![Fit-check model, cover lifted](hardware/CO2%20Monitor_EXPLODED.png)

*KiCad 3D renders of the fit-check model in `hardware/`, not photographs. They do
not record the as-built standoff height, which is the 3 mm above.*

### As built

<p align="center">
  <img src="hardware/as-built/open-both-boards.jpg" width="49%" alt="Cover off: the carrier with the XIAO on the left and the SCD30 breakout on the right, with the antenna looped between them">
  <img src="hardware/as-built/open-xiao-side.jpg" width="49%" alt="Cover off, from the XIAO's end: the USB-C plug, the antenna on its u.FL socket, and the QT cable in PH1">
</p>
<p align="center">
  <img src="hardware/as-built/closed-cable-exit.jpg" width="35%" alt="Closed: a white braided USB cable leaves through a notch at a corner of the vent slots">
  <img src="hardware/as-built/closed-vent-side.jpg" width="62%" alt="Closed, from the side: small red and green lights show through the vent slots">
</p>

*Top row: 2026-10-27. Bottom row: 2026-11-01 [M: photo EXIF].*

**Steady green through the slots is not a fault.** It is the breakout's own LED,
and the steady red is the XIAO's, marked CH. Both are lit in the open photos while
the carrier's LED is dark. The carrier's LED is the fault light. It is also green,
but it strobes at 5 Hz.

## Firmware

[`esphome/co2-node-common.yaml`](esphome/co2-node-common.yaml) holds all the
behaviour. [`bedroom-co2-node.yaml`](esphome/bedroom-co2-node.yaml) and
[`family-room-co2-node.yaml`](esphome/family-room-co2-node.yaml) hold only
`substitutions`, their own API encryption key, and the `packages:` include. Both
nodes therefore run the same behaviour from one copy, and a fix made once
reaches both.

### Entities

| Entity | Kind | Notes |
|---|---|---|
| CO2 | sensor, ppm | The 1-minute mean of CO2 (2 s), sent once a minute (1.4; to 1.3, the 60 s reading). **Unknown** at the end of the minute in which CO2 (2 s) goes unknown |
| CO2 (2 s) | sensor, ppm | Every reading, every 2 s. **Unknown** when the sensor has been silent for 240 s. Added in 1.4. Up to 43,200 states a day in the recorder [D: 86,400 / 2]; fewer when readings repeat, since HA records only changes |
| CO2 Sensor Fault | binary_sensor, problem | On from 240 s of silence until the next good reading |
| CO2 Stale Reboots | sensor, diagnostic | Recovery reboots in a row, 0 to 3. Cleared by a good reading |
| Node Status, WiFi Signal, Uptime, Free Heap, Loop Time | diagnostics | |
| Node ESPHome Version, Reset Reason | diagnostics | |
| Node Restart | button | |
| LED Test | button, config | Strobes the LED for 15 s, to prove the LED and that it can be seen. Added in 1.1 |
| Calibration | text, diagnostic | 1.4: `2 s rate; FRC wait (2 min after boot)`, then `2 s rate; FRC ready`, plus the last result; sent only when it changes. (1.2-1.3: `60 s rate`, or the window's `wait` / `ready`.) Added in 1.2 |
| SCD30 Temperature (self-heated), SCD30 Humidity (self-heated) | sensor, diagnostic | The SCD30's own on-board sensor; it reads warm and dry, so it is not the room's T/RH. 1-minute means from 1.4. **Unknown** with CO2 when the sensor is silent. Added in 1.3 |

**The LED is a fault light (1.1, 2026-10-27).** It strobes at 5 Hz while CO2 Sensor
Fault is on, including after a recovery reboot, and is dark the rest of the time.
`harness/led.py` tests the LED lambda both ways, the way `faults.py` tests the watchdog.

**The SCD30 temperature and humidity are diagnostics, not room readings (1.3,
2026-10-27).** The SCD30 heats itself, which skews both readings [S: SCD30
Interface Description v1.0-D1, p15], and the rooms already have their own T/RH
sensors. Firmware 1.0 to 1.2 left them out for that reason. 1.3 adds them
because calibration assumes the sensor is at the temperature of the air it
reads [S: SCD30 Design-In Guidelines D1, p2], and this is the only way to see
that it is.

### Settings that matter

| Setting | Value | Why |
|---|---|---|
| `automatic_self_calibration` | `false` | Moment 1 above |
| `filters: filter_out` | `0.0` | Moment 2 above |
| `altitude_compensation` | `157m` | House elevation about 515 ft [D: 515 × 0.3048 = 156.97 m] |
| `update_interval` | `2s` | 1.4 (was `60s`): the rate FRC is taken at; see below. The watchdog's 240 s is about 120 missed reads |
| `copy` + `throttle_average` | `60s` | 1.4: CO2 is the 1-minute mean of CO2 (2 s); SCD30 temperature and humidity are 1-minute means too |
| `min_version` | `2026.10.0` | The version it was last compiled on. Raise it only after a recompile |

### Calibration: outdoors, by hand

With ASC off, **forced recalibration (FRC) is the only calibration path.**
Sensirion's ±50 ppm lifetime drift figure holds only with ASC or FRC in use
[S: Sensirion SCD30 datasheet v1.0-D1, Table 1, p2; not in this repository].
The node exposes one API action, `forced_recalibration(reference_ppm)`
(1.4; 1.2 and 1.3 also had `frc_prepare`, removed with the 60 s rate):

1. Take the node outdoors, or to an open window in steady air.
2. Leave it powered and reading there for several minutes.
3. Check that Calibration reads `2 s rate; FRC ready`. Sensirion requires a
   2 s measurement rate for at least two minutes before FRC [S: SCD30
   Interface Description v1.0-D1, p14]. From 1.4 the node always measures
   at 2 s, so that holds from 2 min after every boot; before then Calibration
   reads `2 s rate; FRC wait (2 min after boot)`. (1.2-1.3: call `frc_prepare`
   first and wait for its window's `ready`.)
4. At `ready`, and only when the last 3 minutes are flat, call
   `forced_recalibration` with the outdoor reference. The rule used on
   2026-10-27: each minute's sd <= 5 ppm, the 3 minute means within 5 ppm
   of each other, and the 3-min mean no higher than 469 ppm [D: 426 + 43,
   the accuracy at 426 from p1]. There is deliberately no lower bound: a
   plume can only raise outdoor CO2, so a flat reading below 426 is the
   offset FRC exists to remove. The first rule had a lower bound, and it
   rejected a flat window that read about 82 ppm low (R13, CHANGELOG
   2026-10-27). Watch the SCD30 Temperature (1.3) too: the sensor should
   be near the outdoor temperature [S: SCD30 Design-In Guidelines D1, p2].
   The global background was 426.07 ppm in September 2026 [S: NOAA GML,
   Mauna Loa monthly mean, gml.noaa.gov/ccgg/trends, updated 2026-10-09].
   A local outdoor offset above that is [I] and is not used.
5. Calibration then reads `applied N ppm`, or the reason it was not.

Last applied: bedroom node, 2026-10-27 17:01, on the front porch, 426 ppm.
Before it, the 3-min mean was 340.9 ppm; afterwards the reading was 425.7
[M]. It survived the window-end reboot: "PERSIST: PASS (after - before =
-2.0 ppm, limit 43)" [M, 3 readings either side]. That the porch air was
near 426 is [I], falsified by a reference meter there reading near 341.
After 2 of 3 boots that day the first readings started low and climbed
for about 4 min [M]; judge nothing from the first 5 min after a boot.

**Correction, 2026-10-27 17:50 (R13): the cause is the measurement rate,
not the boot.** Each climb began when `frc_prepare` moved the rate from
60 s to 2 s; after the 16:53:57 OTA the 60 s readings held 278, 277 until
`frc_prepare` at 16:55:41 [M]. Each return to 60 s did the reverse,
holding about 4 min and then falling: 340 to 279 after 16:46:26, and 454
to 379 after the 17:15:46 window-end reboot [M]. In the same air the 60 s
reading sat 60 to 70 ppm below the 2 s reading [D: 338.5 - 278, 343.0 -
277, 448.9 - 381; n = 3 transitions, one unit, one afternoon]. The
mechanism is unknown. FRC is taken at 2 s, as p14 asks, and the node runs
at 60 s, so its readings likely sit about 65 ppm below the reference [I:
falsified by the node, outdoors at 60 s and settled, reading near 426].
The PERSIST figure compared 2 s readings with 60 s readings that had not
fallen yet: it shows the calibration was not lost (at 60 s, 277 before
the FRC and 379 after it [M]), not that it is accurate. Judge nothing for
10 min after a change of rate.

**The remedy, firmware 1.4 (2026-10-27, Bill: "measure every 2 s all the
time and send HA a 1-minute average and show both on the graphs").** The
node now always measures at 2 s, the rate the FRC was taken at. Before the
OTA the bedroom read 921 ppm at 60 s, falling about 1 ppm/min [M: n = 12,
18:01-18:13]. The 2 s rate started with the 18:13:23 boot. About 2 min
later CO2 (2 s) read 1005 to 1010 [M: n = 9, 18:15], a step of about +86 ppm
[D: 1007.4 - 921.4]. The 1-minute means were 931.1, 995.4, 1006.5 and 999.4
[M: 18:14:24 to 18:17:24]; the first one held the climb, as the earlier
switches did. The settled means are +78 to +85 [D: 999.4 - 921.4; 1006.5 -
921.4]. The prediction, stated before the OTA, was +60 to 70 [I]. The
direction held and the step came out larger. One switch, one room, one
evening; who was in the room was not recorded.

(1.2-1.3) The window ends with a reboot 20 min after `frc_prepare`. Setup writes the
60 s rate back, because the SCD30 keeps its interval in non-volatile memory
[S: same document, p9]; a forgotten window cannot leave it at 2 s.
From 1.4, setup writes 2 s at every boot in the same way.

The node refuses a call before `ready` (1.4: in the first 2 min after a
boot), or a reference outside 400 to
2000 ppm, and Calibration shows the refusal. The time check runs first,
so a test call with 399 can never apply.
**Never call it from an automation.** A reference given indoors bakes the
room's excess CO2 into every later reading.

### The watchdog

A 30 s interval measures the age of the last good reading. It uses unsigned
arithmetic, so it survives the 49-day `millis()` wrap.

| Age of last reading | Action |
|---|---|
| 240 s | CO2 goes unknown, CO2 Sensor Fault turns on, a warning is logged |
| 900 s | Recovery reboot, if fewer than 3 in a row so far. The count is stored in flash, so it survives the reboot |
| after the 3rd reboot | No more reboots. The node stays online, reporting the fault |

A recovery boot starts with the fault still on, so Home Assistant never sees a
"healthy" gap between reboots. The first good reading clears the fault and the
count. Why 240 s: four missed 60 s reads always raise the fault, and three can,
if a 30 s tick lands just before the fourth read is due. After boot, the dropped 0 ppm reading comes
at about 60 s and the first real one at about 120 s, which leaves about 120 s of
margin [I: falsified if a boot with a working sensor logs "no SCD30 reading"].
1.4: at 2 s, 240 s is about 120 missed reads, and the first real reading comes
at about 4 s, so the boot margin is about 236 s [I: same falsifier]. CO2 (2 s)
goes unknown at 240 s; the 1-minute means (CO2, temperature, humidity) go
unknown at the end of the minute that holds no number, by 330 s [M: harness S2].

### Building

1. Copy the three files in `esphome/` into your ESPHome config directory.
2. Provide a `secrets.yaml` with these keys: `wifi_ssid`, `wifi_password`,
   `ap_password`, `ota_password`, `api_key_bedroom_co2_node`,
   `api_key_family_room_co2_node`.
3. Compile with ESPHome 2026.10.0 or later (the `min_version`; 1.4 was built on it). Do the first flash over USB, then
   use OTA. Logging runs over the C3's native USB Serial/JTAG, which frees GPIO20
   for the LED.

Neither node file sets `wifi: use_address` yet. Add your DHCP reservation there
if your ESPHome host cannot resolve `.local` names.

## The watchdog harness

`harness/` runs the watchdog's real lambdas on a PC, against simulated time.

- [`gen.py`](harness/gen.py) extracts the `on_boot`, `on_value` and `interval`
  lambdas **verbatim** from `co2-node-common.yaml`, and wraps them in
  [`sim.cpp.in`](harness/sim.cpp.in). The lambda text is never retyped, so the
  test runs exactly what the firmware runs.
- `sim.cpp.in` stubs `millis()` (including the 32-bit wrap), the restored
  globals, `App.safe_reboot()`, the entities and (1.4) `throttle_average`, as
  ESPHome 2026.10.0's `filter.cpp` implements it. It runs eight scenarios: healthy,
  swept over boot, tick and averaging phases;
  a late first read at about 303 s; a sensor that dies and never returns; one
  that dies and returns at 50 min; a 100 s glitch; a 600 s glitch that recovers;
  healthy across the `millis()` wrap, swept over the tick phase in 500 ms steps;
  and dead from power-up.
- [`faults.py`](harness/faults.py) proves the test can fail. It runs the clean
  config, which must PASS, then eleven single-span faults, each of which must FAIL:
  the NaN guard removed, the reboot cap raised to 4, the stale threshold cut to
  24 s, wrap-unsafe age arithmetic, a recovery boot that clears the fault, and
  (1.3) a stale SCD30 temperature or humidity left showing, or blanked while
  healthy; (1.4) a stale CO2 left showing, the NaN sent to the mean instead of
  the 2 s reading, or the 2 s reading blanked while healthy.

```
pip install ziglang pyyaml
python harness/faults.py esphome/co2-node-common.yaml harness/work
```

The last line should read `FAULTS: PASS (0 of 12 directions wrong)` [M, 2026-10-27,
firmware 1.4; the clean config `RESULT: PASS (224 checks)`]. Toolchain last recorded as Python 3.14.3, ziglang 0.16.0 and
PyYAML 6.0.3 [M, 2026-10-18].

**What the harness does not prove:** anything about the SCD30 driver, the I2C
bus, or ESPHome's own flash storage. It shows that the lambdas, given the stubbed
behaviour, do what this README says. The stub for `safe_reboot()` persisting the
reboot count was taken from ESPHome 2026.9.1's shutdown order, where the globals
store themselves before the preferences flush. A different ESPHome version needs
that re-read.

## Working on the board

Open `hardware/CO2 Monitor.kicad_pro` in **KiCad 10**. The in-repo 3D models
resolve through `${KIPRJMOD}`, so a fresh clone renders the assembly without any
path fixing.

**This is a fit-check model, not a board to fabricate.** Its tracks, vias,
outline, and footprint placement and pads are identical to the carrier board's
own file [M: 69 tracks and vias, 8 outline items and 10 footprints compared,
2026-10-18]. The Hammond base and cover models hang on the SCD30 footprint.

Know these before you file a bug against it:

1. **The design rules belong to another board.** `CO2 Monitor.kicad_pro`
   carries a minimum clearance of 0.2032 mm and a copper-to-edge clearance of
   0.025 mm, inherited from an unrelated cap-touch board. The carrier's own
   rules are not in this repository. Set the rules yourself before any revision.
2. **`kicad-cli pcb drc` reports 16 to 18 findings, and the count varies from
   run to run on an unchanged file** [M: 6 runs, 2026-10-18]:

   | n | severity | rule | cause |
   |---|---|---|---|
   | 7 to 9 | error | `clearance` | 0.2000 mm SCL/SDA gaps against the inherited 0.2032 mm minimum. KiCad reports a different selection of track pairs on each run, always among the same 11 tracks |
   | 4 | warning | `lib_footprint_mismatch` | C1, LED, PH1, R1 differ from their library versions |
   | 4 | warning | `silk_edge_clearance` | cosmetic |
   | 1 | warning | `lib_footprint_issues` | U1: library `UPS_Custom` is not in this project's library table |

   Compare DRC results by the objects they name, not by the count.
3. **7 model references do not resolve:** 5 hidden ones, and 2 visible
   duplicates of the XIAO that point at files not in this repository. The XIAO
   renders from `3d/`, once.
4. **The footprint library's own 3D paths are broken.** The `.kicad_mod` files in
   `CO2_Monitor/CO2_Monitor.pretty/` point at paths that do not exist relative to
   this project. The board stores its footprints inline, and those copies are the
   ones that render, so this matters only if you re-place a footprint from the
   library. The library is also not registered in a `fp-lib-table`.

## Third-party assets

Full detail, including the terms for each file, is in
**[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)**. These files are *not*
covered by this repository's own licences.

| Asset | Origin | Terms |
|---|---|---|
| `hardware/3d/4867 Adafruit SCD30.step` | Adafruit, `Adafruit_CAD_Parts` | MIT |
| `hardware/adafruit-scd30/` | Adafruit, `Adafruit-SCD-30-PCB` | CC BY-SA 3.0 |
| `hardware/3d/seeed-studio-xiao-esp32-c3.step` | Seeed Studio | vendor file |
| `hardware/CO2_Monitor/CO2_Monitor.3dshapes/` | Hammond, split into base and cover | vendor file, modified |
| `hardware/3d/usb-c-…snapshot.1/` | GrabCAD community model | **author and licence not recovered**; delete it if that matters to you. It also appears in the two renders |
| `docs/*.pdf` | Hammond, Seeed, Sensirion, Adafruit | publisher's copyright |

## Credentials

Every credential resolves through ESPHome `!secret`. No `secrets.yaml` is
committed, and the repository's `.gitignore` excludes one. Each commit is
scanned by gitleaks at commit time, and the full history was scanned before
publication, with this repository's own rules. Those rules extend the defaults
to catch inline Wi-Fi and OTA credentials.

---

## License

Three licences, because this repository holds three different kinds of work:

| Content | Paths | Licence |
|---|---|---|
| Hardware design | `hardware/` | [CERN-OHL-S v2](LICENSE-HARDWARE) |
| Code | `esphome/`, `harness/` | [MIT](LICENSE-CODE) |
| Documentation | this README | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |

See **[LICENSE](LICENSE)** for the full breakdown and attribution examples, and
**[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)** for the vendor files that
none of the above covers.

```
Copyright (C) 2026 William K. Collis

This source describes Open Hardware and is licensed under the CERN-OHL-S v2.

You may redistribute and modify this source and make products using it under
the terms of the CERN-OHL-S v2 (https://ohwr.org/cern_ohl_s_v2.txt).

This source is distributed WITHOUT ANY EXPRESS OR IMPLIED WARRANTY, INCLUDING
OF MERCHANTABILITY, SATISFACTORY QUALITY AND FITNESS FOR A PARTICULAR PURPOSE.
Please see the CERN-OHL-S v2 for applicable conditions.

Source location: https://github.com/wkcollis1-eng/CO2-Monitor
```

---

## 💝 Support This Project

[![Sponsor on GitHub](https://img.shields.io/badge/Sponsor-%E2%9D%A4-EA4AAA?style=for-the-badge&logo=githubsponsors&logoColor=white)](https://github.com/sponsors/wkcollis1-eng)
[![Buy Me A Coffee](https://img.shields.io/badge/Buy%20Me%20A%20Coffee-ffdd00?logo=buy-me-a-coffee&logoColor=black)](https://www.buymeacoffee.com/wkcollis)

If the watchdog design or its harness saved you time on your own sensor node,
sponsorship funds continued instrumentation, hardware and documentation.
