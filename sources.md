# Sources

## Manufacturer material

Ecowitt. (n.d.). *WH52 soil sensor*. https://www.ecowitt.com/shop/goodsDetail/371

Ecowitt. (2026). *WH52 soil sensor user manual*.
https://oss.ecowitt.net/uploads/20260130/WH52UserManual.pdf
Gives the WH52 temperature range as −40 to +60 °C, moisture accuracy ±5 percent,
conductivity accuracy ±100 µS/cm below 1,000 and ±15 percent above, an FR-4 probe
and the FDR method, and notes that readings below 0 °C are unreliable. Our
per-unit spreads sit inside those tolerances, which is worth knowing before
treating them as defects.

Ecowitt. (2025). *WH51 soil moisture sensor manual*.
https://oss.ecowitt.net/uploads/20251226/WH51Manual.pdf

Federal Communications Commission. (n.d.). *FCC ID WA5WH51, Fine Offset
Electronics soil moisture sensor*. https://fccid.io/WA5WH51
Internal photographs are published. The schematic and block diagram are marked
confidential and are not available. No filing for the WH52 was located.

## Commodity module documentation

Seeed Technology. (2020). *Soil moisture, temperature and EC sensor user manual,
S-Temp&VWC&EC-02*.
https://files.seeedstudio.com/wiki/Soil_Moisture_Temperature_EC_Sensor/SoilMoisture_Temperature_ECSensorUserManual-S-Temp&VWC&EC-02.pdf
Source of the register map, the −40 to +80 °C range, the 0 to 10,000 µS/cm
conductivity range, and the 2 percent per degree conductivity temperature
coefficient discussed in [hardware.md](hardware.md).

DFRobot. (n.d.). *RS485 soil temperature, moisture and EC sensor, SEN0601*.
https://wiki.dfrobot.com/sen0601/
Publishes accuracy in two bands, ±3 percent to 10,000 µS/cm and ±5 percent from
10,000 to 20,000, which supports the presence of internal range switching.

## Soil physics

Topp, G. C., Davis, J. L., & Annan, A. P. (1980). Electromagnetic determination of
soil water content: Measurements in coaxial transmission lines. *Water Resources
Research, 16*(3), 574–582.
The standard conversion from dielectric permittivity to volumetric water content,
used in [interpretation.md](interpretation.md). Fitted for mineral soils.

Wilczek, A., Szypłowska, A., Skierucha, W., Cieśla, J., Pichler, V., & Janik, G.
(2012). Determination of soil pore water salinity using an FDR sensor working at
various frequencies up to 500 MHz. *Sensors, 12*(8), 10890–10905.
https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3472864/

⚠ Earlier versions of this file cited the above as "Skierucha & Wilczek (2012)"
under the title *A FDR sensor for measuring complex soil dielectric permittivity in
the 10–500 MHz frequency range*. That is a different paper: Skierucha & Wilczek,
*Sensors* **2010**, 10(4), 3314–3329, PMC3274183. We had merged a 2010 title with a
2012 identifier and credited a six-author paper to two of its authors. Corrected
2026-09-11.
Cited for the approach of determining bulk electrical conductivity from the
imaginary part of the complex permittivity, which its abstract describes as done
"without disregarding the dielectric losses". **We have only read the abstract.**
An earlier version of this file credited it with a specific direction and specific
residual figures for the salinity effect; we could not confirm either from the
text available to us, and have removed both.

The three below were read while trying to work out whether salinity should change
how we read moisture. **No claim in this repository rests on any of them**, and we
have not gone back to verify their contents against anything we wrote. They are
listed so that someone following the same question has the same starting points.

Fragkos, A., Loukatos, D., Kargas, G., & Arvanitis, K. G. (2024). Response of the
TEROS 12 soil moisture sensor under different soils and variable electrical
conductivity. *Sensors*. https://www.ncbi.nlm.nih.gov/pmc/articles/PMC11014125/
⚠ Earlier versions attributed this paper to Kizito and colleagues, who are not
authors of it; that appears to be a confusion with a different, older paper on a
different sensor. Corrected 2026-09-11.

*Advances in calibration methods for FDR-based capacitive soil moisture sensors*.
https://pmc.ncbi.nlm.nih.gov/articles/PMC13259125/

*Impact of soil salinity, texture and measurement frequency on the relations
between soil moisture and 20 MHz–3 GHz dielectric permittivity spectrum*.
https://www.sciencedirect.com/science/article/abs/pii/S002216941930890X

## Software

merbanan. *rtl_433*. https://github.com/merbanan/rtl_433
The WH52 decoder, `src/devices/fineoffset_wh52.c`, contributed as pull request
3602 and merged July 13, 2026. Sample captures contributed to
`merbanan/rtl_433_tests` as pull request 508.

vgabor99. *Improve WH52 battery and conductivity reporting*. Pull request 3668,
merged August 26, 2026. Corrected the battery voltage location to byte 20 and
renamed the conductivity field.

vgabor99. *Fix wh52 battery reporting 2*. `merbanan/rtl_433_tests` pull request
519, opened August 23, 2026. The paired change updating the regression
expectations for the rename above.

It was not merged, and for about two weeks the WH52 regression failed: the decoder
emitted the new field names while the tests still expected the old ones. The
expectations were corrected on September 10, 2026 in commit `046e7e2` by Christian
Zuckschwerdt, which fixed the suite without merging the pull request. It was
closed on September 21, 2026, and in the same thread vgabor99 reported the byte 15
battery test described in the errata.

vgabor99. Comment on `merbanan/rtl_433_tests` pull request 519, October 11, 2026,
18:11 UTC, with a postscript at 18:20 UTC.
https://github.com/merbanan/rtl_433_tests/pull/519#issuecomment-6112095570
Five 868 MHz units through a distilled-water salt series and an open-air check,
with the three data files kept in
[data/vgabor99-868-20261011/](data/vgabor99-868-20261011/). Permission to include
them was given in the same thread on October 17, 2026.

Verstreubulator. *Change [Fineoffset-WH52] Add moisture_raw and ec_range fields*.
`merbanan/rtl_433` pull request 3710, opened September 22, 2026, with tests in `merbanan/rtl_433_tests`
pull request 527. A second commit on October 17, 2026 corrected its byte comments
after vgabor99's data. Both were merged on November 28, 2026.
https://github.com/merbanan/rtl_433/pull/3710
https://github.com/merbanan/rtl_433_tests/pull/527

pbkhrv. *rtl_433 Home Assistant add-ons*.
https://github.com/pbkhrv/rtl_433-hass-addons
The add-on used for all radio captures in this work.
