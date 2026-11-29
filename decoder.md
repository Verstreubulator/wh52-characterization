# Reading the Raw Fields

The production decoder in rtl_433 emits moisture, temperature, conductivity and
battery voltage, which is what most people want. It does not emit the raw moisture
measurement or the conductivity range indicator, and much of the analysis in this
repository rests on those two. This section explains how to read them.

## Attribution

The frame layout was worked out in July 2026 and contributed to rtl_433 as pull
request 3602, with sample captures as rtl_433_tests pull request 508.

The battery decode is not ours. Our original submission placed battery voltage at
byte 15, which was wrong; the correlation held only because all four of our
sensors happened to be at nearly the same voltage. It was corrected by vgabor99,
who located it at byte 20 and also renamed the conductivity field, in pull request
3668. That work stands on its own and should be credited separately from ours.

The analysis and measurements in this repository were carried out with Claude
(Anthropic), which did the capture scripting, the curve fitting, and much of the
reasoning in [interpretation.md](interpretation.md). Several of the errors listed
in [errata.md](errata.md) are its as well, and it caught and corrected most of
them.

## The frame

Transmission is FSK with pulse-coded modulation, 58 microsecond bit width, with
the preamble `aa aa aa 2d d4`. The payload is 24 bytes. This is the same
modulation and preamble as the WH51, but the family byte differs, so the WH51
decoder correctly ignores these frames.

| Byte | Contents | Status |
|---|---|---|
| 0 | Family identifier, always `0xA2` | Known |
| 1 to 3 | Device identifier, 24 bits | Known |
| 4 | Bits 7 to 5: transmission boost counter. Bits 4 to 0: temperature, high bits | Known |
| 5 | Temperature, low byte | Known |
| 6 | Moisture percentage, 0 to 100 | Known |
| 7 | Raw moisture measurement, low byte | Known |
| 8 | High nibble: raw moisture, high bits. Low nibble: conductivity, bits 16 to 19 | Known |
| 9 | Conductivity, bits 15 to 8 | Known |
| 10 | Conductivity, bits 7 to 0 | Known |
| 11 | High nibble: conductivity range indicator, 1 to 13 seen. Low nibble: always 6, on both bands | Behavior known, rule not |
| 12, 13 | Constant per unit, and differs between most units. vgabor99's two newer 868 MHz units share `0x6c 0xc0` | **Unknown**, possibly batch-level rather than per-unit |
| 14 | `0x93` on all eight of our units and on vgabor99's three older 868 MHz units, `0x13` on their two newer ones. Only bit 7 differs | **Unknown**, not per-unit; looks batch- or revision-level |
| 15 | Constant per unit, differs between units. Does not change with battery voltage (vgabor99: seven batteries, 1.28 to 1.62 V, two 868 MHz units) | **Unknown**, not voltage |
| 16, 17 | Constant per unit, differs between units | **Unknown** |
| 18 | `0x7b` on seven of our units and one of vgabor99's, `0x8c` on one of ours and three of theirs, `0x7c` on one of theirs | **Unknown**; varies between units but takes only three values across thirteen |
| 19 | Constant per unit, differs between units | **Unknown** |
| 20 | Battery voltage | Known (vgabor99) |
| 21 | `0x08` on our units with identifiers beginning `0x005`, `0x09` on ours beginning `0x007` and on vgabor99's three older units, `0x0F` on their two newer ones. The identifier does not predict it: `0x0077b2` lies between two `0x09` units and reads `0x0F` | Probably a batch or revision marker |
| 22 | CRC-8, polynomial `0x31`, initial value `0x00`, over bytes 0 to 21 | Known |
| 23 | Sum of bytes 0 to 22, modulo 256 | Known |

Roughly a third of the frame remains undecoded. Bytes 12 through 19 are constant
for a given sensor and mostly differ between sensors, which suggests factory
calibration data or a serial number, but we have not been able to demonstrate what
they mean. Bytes 14 and 21, and on two units bytes 12 and 13, look more like a batch
or revision than an individual unit.
They are listed here in the hope that someone else can.

## Conversions

```
temperature_C  = (((b4 & 0x1F) << 8) | b5) * 0.1 - 40.0
moisture_pct   = b6
moisture_raw   = ((b8 & 0xF0) << 4) | b7                     12 bits
ec_raw         = ((b8 & 0x0F) << 16) | (b9 << 8) | b10       20 bits
conductivity   = ec_raw / 25.6                               microsiemens per cm
battery_mV     = b20 * 20
ec_range       = b11 >> 4
```

The 25.6 divisor was fitted empirically in July against readings from the
manufacturer's gateway, over a stepped salt-water series of eleven points from 340
to 7,430 µS/cm. Byte 11 was not recorded then, so which indicator values that span
covered is not known; what it does establish is that the divisor was not fitted in
the lowest range alone. An earlier version of this file said it was checked only at
range 1, which was wrong.
Ranges above 8 remain unchecked.

**The raw moisture value is not a separate measurement on every unit.** On
vgabor99's two newer units, the ones with byte 21 at `0x0F`, every transmission
satisfies `moisture_raw = 192 + round(14.52 × moisture_pct)`. They only reported
0 percent and 95 to 100 percent, so that is shown at those values only, but there
the field adds nothing to the percentage. On our four back lawn units and
vgabor99's three older ones it is a real measurement. Check a unit before relying
on it.

Reported conductivity moves in steps of about 10 µS/cm, on both bands, so a
change smaller than that is not resolved. See [behavior.md](behavior.md).

Byte 8 carries two unrelated fields at once. Its high nibble belongs to the raw
moisture value and its low nibble to the conductivity value. This looks like an
error when read cold, and it is not.

## Checking a frame

Both check bytes should be verified. We recorded one frame in 671 that passed the
sum check while decoding to a temperature of 89 °C, a conductivity of 10 µS/cm on a
sensor lying in air, and a byte 11 whose low nibble is 12 where every other frame we
have has 6. The CRC would have rejected it.

An earlier version of this file offered a second worked example, a capture whose
frame appeared to fail both check bytes with only its battery voltage looking
absurd at 3,240 mV. That frame was not corrupt. Our decoder had slipped bits in the
tail of a weak burst; demodulated independently it passes both check bytes and
gives 1,620 mV, and it is now in the inventory. The episode is described in
[errata.md](errata.md), and it is the reason the capture inventory is built from
two independent demodulators rather than one.

**Do not use byte 11 as a validity check.** It was constant across every frame we
had at the time, and using it as a filter seemed harmless. It is not: the moment
the sensor changed range, that filter discarded exactly the frames that
demonstrated the behavior. This cost us about twenty minutes of confusion and is
described in [errata.md](errata.md).

## Capturing frames yourself

Since [rtl_433#3710](https://github.com/merbanan/rtl_433/pull/3710) was merged on November 28, 2026, the standard `Fineoffset-WH52`
decoder reports `moisture_raw` and `ec_range` itself. That is in rtl_433 built from
the master branch; the latest tagged release, 25.12, predates it. The flex decoder
specification below is how every frame in this work was captured. It still recovers
the whole payload from any rtl_433, including the bytes no decoder interprets yet:

```
rtl_433 -f 915M -X 'n=wh52raw,m=FSK_PCM,s=58,l=58,r=5000,preamble=aa2dd4'
```

This runs alongside the normal decoders and does not interfere with them. It
matches WH51 frames as well, which are shorter and can be ignored. On the 868 MHz
variant the same specification works at `-f 868.35M`; vgabor99 recorded every file
in [data/vgabor99-868-20261011/](data/vgabor99-868-20261011/) that way, and the
layout above held on all five of their units.

The parser in [tools/wh52_parse.py](tools/wh52_parse.py) turns the resulting hex
payload into the fields above. It reads from standard input or from an MQTT topic.

If you would rather check the decode than reproduce the conditions, the raw radio
recordings in [data/captures/](data/captures/) can be replayed straight into
rtl_433 with `-r`, and every one of them is listed with its expected decode.

If you are running rtl_433 as a Home Assistant add-on, the same specification can
be added to `rtl_433.conf.template` as a `decoder` line. It is additive and does
not affect existing decoding. The add-on's next version is built from master, so
it already reports the two new fields without it.

## Reproducing the conductivity conditions

For anyone wanting to exercise the parts of the decode that soil never reaches, ordinary table salt in
tap water is sufficient. No reference meter is needed, because the sensor's own reading is what you are
testing against.

Rough dosing, measured on about 350 ml: a shaker tap adds around **245 µS/cm**, and an eighth of a
teaspoon around **3,300 µS/cm**. Conductivity stops being proportional to concentration above roughly
10 g/l, so the higher steps overshoot those figures.

Useful targets:

| To reach | Aim for | Why |
|---|---|---|
| carry bits 1 | 2,600 – 5,100 µS/cm | first time the top bits are non-zero |
| carry bits 2 | 5,150 – 7,600 | second carry |
| carry bits 3, and the clamp | add a rounded quarter teaspoon | the ceiling, and the highest carry possible |

Allow three minutes after stirring — for the salt to dissolve and for the temperature to settle, since
dissolving shifts it. The sensor transmits every ten seconds while a reading is changing and every
seventy once it has settled, so the return to the slow interval is a reliable stopping signal.

Two practical warnings. **Rinse and dry the blades thoroughly afterwards**; a rinsed but still-damp
sensor read 46–76 µS/cm as the film concentrated. And if you are pulling raw captures from a rolling
buffer, **identify and fetch in one operation** — see [errata.md](errata.md).

## The proper fix

This was a workaround. The correct solution was for the raw moisture value and the
range indicator to be emitted by the production decoder, so that nobody needs a
flex decoder to read them. That change belongs in `fineoffset_wh52.c` upstream and
was submitted on September 22, 2026 as [rtl_433#3710](https://github.com/merbanan/rtl_433/pull/3710)
(the decoder) with paired tests [rtl_433_tests#527](https://github.com/merbanan/rtl_433_tests/pull/527).
On October 17, 2026 a second commit corrected its byte comments after vgabor99's
868 MHz data, including the raw moisture caveat above; the decoder's output did not
change. Both were merged on November 28, 2026, and this section is now historical.
