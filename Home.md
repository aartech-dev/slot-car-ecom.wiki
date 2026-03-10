# The Remora1 eCom

## PWM Frequencies

I just put out a couple of Remora 1 binaries in https://github.com/adrianblakey/slot-car-ecom/tree/main/bin that are built from a fork of the ESCape32 git repo. that’s here: https://github.com/adrianblakey/ESCape32 They permit the freq_min to be set up to 72kHz and freq_max to a corresponding 144kHz.

### ESCape32 Settings

The documented settings in the code are:
- `freq_min` — Minimum PWM frequency (kHz), range **[16..48]**
- `freq_max` — Maximum PWM frequency (kHz), range **[16..96]**

A smooth transition from `freq_min` to `freq_max` occurs across the 30–60 kERPM range.

So the firmware permits up to **96 kHz** at high RPM, which is quite reasonable. The more important constraints are the *lower* bounds — 16 kHz minimum — and the *upper* bound of 48 kHz for `freq_min`.

### Hard limits imposed by the AT32F421 hardware

The AT32F421 is a Cortex-M4 running at **120 MHz**. Its advanced timer (TMR1) is a 16-bit timer, giving an Auto Reset Range (ARR) range of 0–65535. The practical upper frequency limit is:

| PWM Freq | ARR value | Duty cycle resolution |
|---|---|---|
| 96 kHz | 1249 | ~10 bits |
| 128 kHz | 937 | ~10 bits |
| 200 kHz | 599 | ~9.2 bits |
| 480 kHz | 249 | ~8 bits |

**Theoretical maximum**: 120 MHz / 2 = **60 MHz** (ARR=1), but obviously useless for motor control. A practical maximum with acceptable duty resolution (~8 bits minimum) is around **470 kHz**.

However, the firmware's *real* ceiling is lower for a different reason:

### The ISR timing constraint

ESCape32 runs a commutation Interrupt Service Routine (ISR) that must execute within one PWM period. At 96 kHz, each period is only **10.4 µs**. At 120 MHz, that's roughly 1,250 CPU cycles per period — enough for the current ISR. But as frequency rises, the interrupt service time begins to eat into actual PWM duty cycle resolution and may eventually cause the ISR to overrun. The author likely chose 96 kHz as the ceiling because it's safe across all supported MCUs including the slower STM32F051 (48 MHz), which could not support much above 48 kHz.

---

### Why high-Kv motors benefit from higher PWM frequencies

High-Kv motors (low inductance, high pole count) have very short electrical time constants. At lower PWM frequencies, the ripple current per switching cycle is large relative to the average current, causing:
- Increased winding losses and heating
- Coarser torque control
- Potential demagnetisation effects at light load

Raising the PWM frequency reduces ripple current, smoother torque delivery, and reduces audible noise. 48–96 kHz is already good for most motors up to ~10,000 Kv. For very high Kv motors (>15,000 Kv), 96–150 kHz may provide measurable benefit.

---

### Recommended AT32F421-specific patch

The `freq_min` and `freq_max` are **not independent settings** in the existing code. They are coupled by a single encoded value `x`, with a hard-wired 1:2 ratio. Let me break it down:

See: https://github.com/adrianblakey/ESCape32/blob/master/src/io.c#L503

---

### What the ESCape32 code does

```c
x = (cfg.freq_min >> 2) + 1   // decode: x = (freq_min / 4) + 1
```
Valid range enforced: `6 ≤ x ≤ 12`

Which gives:
| x | freq_min (x<<2) | freq_max (x<<3) |
|---|---|---|
| 6 | 24 kHz | 48 kHz |
| 7 | 28 kHz | 56 kHz |
| 8 | 32 kHz | 64 kHz |
| 9 | 36 kHz | 72 kHz |
| 10 | 40 kHz | 80 kHz |
| 11 | 44 kHz | 88 kHz |
| 12 | 48 kHz | 96 kHz |

So `freq_max` is always exactly `2 × freq_min`. You cannot set them independently with this encoding.

---

### The constraints you might want

- `freq_min` up to **96 kHz** → needs x up to **24**
- `freq_max` up to **150 kHz** → this **breaks the 1:2 ratio** (150 is not a power-of-2 multiple of 96)

This means there are two options:

---

### Option A — Keep the 1:2 ratio, just raise the ceiling

Simply extend x's valid range up to 24 (giving freq_min=96, freq_max=192). This loses the ability to target exactly 150 kHz for freq_max, but it's the minimal, safest change:

```c
if ((x = (cfg.freq_min >> 2) + 1) > 24 || x < 6) x = 6;
cfg.freq_min = x << 2;
cfg.freq_max = x << 3;
```

This gives x=24 → **freq_min=96 kHz, freq_max=192 kHz**. If 192 kHz is too high, cap at x=20 (80/160 kHz) or x=18 (72/144 kHz) as a gentler step.

---

### Option B — Decouple freq_min and freq_max with independent validation

This is the proper fix for a freq_max=150 specifically, or independent values. Replace the single-x encoding with two separate clamps:

```c
// freq_min: round down to nearest multiple of 4, clamp 24..96
cfg.freq_min = (cfg.freq_min >> 2) << 2;
if (cfg.freq_min > 96 || cfg.freq_min < 24) cfg.freq_min = 24;

// freq_max: round down to nearest multiple of 4, clamp to [freq_min..192]
// (or whatever absolute ceiling you choose)
cfg.freq_max = (cfg.freq_max >> 2) << 2;
if (cfg.freq_max > 192 || cfg.freq_max < cfg.freq_min) cfg.freq_max = cfg.freq_min << 1;
```

Make sure that whenever `freq_max` is **consumed** downstream (the timer ARR calculation) and confirm it handles values above 96 correctly — which it should if it's doing `ARR = CLK_MHZ * 1000 / freq_kHz` as expected.

---

#### Important caveat on 150 kHz specifically

At 150 kHz on the AT32F421 (120 MHz clock), ARR = 799, giving only about **9.6 bits** of duty cycle resolution. That's borderline acceptable. More critically, check whether the **DSHOT input capture** (not applicable to us) or the **commutation ISR timing** still fits within 6.67 µs (one period at 150 kHz). If the ISR takes longer than that, there will be timing corruption. Option A with x=18 giving 72/144 kHz is a safer real-world target that stays well within budget.

---

### The approach

Unless an exact 150 kHz is needed, **Option A with the cap raised to 18** is the cleanest one-line patch with minimal risk of side effects elsewhere in the codebase.


—--

### Preventing WiFi Link Failures

We have provided a “clamp” circuit to prevent destroying WiFi links if a motor is attached. The [schematic is in git](https://github.com/adrianblakey/slot-car-ecom/blob/main/docs/PSUclamp.pdf), and we have made a [very small number to sell.](https://aart.dev) There is now a [KiCad design to make one in git.](https://github.com/adrianblakey/slot-car-ecom/tree/main/OVclampKiCad)

**Do not attempt to update a Remora using the WiFi link if you have a motor attached to the board unless you have a clamp.**

### Link to the Latest Firmware

You always find the latest firmware on the [ESCape32 github WiKi releases link](https://github.com/neoxic/ESCape32/releases) if you are looking for them to apply to the board using the WiFi link.

Release 15.0 of the firmware [is this binary file.](https://github.com/neoxic/ESCape32/releases/download/rel15/AART1-rev15.0.bin)

Release 15.0 of the [bootloader is this file.](https://github.com/neoxic/ESCape32/releases/download/rel15/BOOT3_PA2_FE-rev4.bin)

### WiFi Link

We’ve experienced issues with the WiFi Link that have resulted in serious damage to the connecting cable and the WiFi link itself.

We have published a clamp circuit that will prevent the issue from happening. In the meantime ...

If you have a motor attached to the Remora board when making changes to it with the WiFi Link - BE VERY CAREFUL. To be perfectly safe - disconnect the motor from the board.

Background - in order to save parameters in the WiFi link, the motor has to be stopped. You do this by moving the slider control at the bottom of the page in the first tab to the right and then the left and then clicking on “Save”. 

Stopping the motor using the slidercan cause the motor to generate a very high voltage that is too much for the skinny cable to carry. The cable becomes a filament, gets very hot the insulation burns off and it smokes and destroys the cable. It can also destroy the WiFi Link adapter and the ESP32 S2 board. You can usually tell if the ESP32 is toast by looking at the mcu, if it has a slight bubble - consider it gone.

If you can’t or don’t want to disconnect the motor and a temporary fix is to disable the complementary PWM to allow the motor to coast when it's stopped - but this is not a desirable permanent setting. There isn’t any other software solution an this issue is a bit specific to slot car racing because we power everything from power supplies not batteries. Power supplies do not like to be run backwards - batteries not so much.

Note: it might be possible to reflash the firmware with the motor attached and not cause this issue - but it’s an expensive experiment.

### Firmware Update

[ESCape32 Rev 14 has been released](https://github.com/neoxic/ESCape32/releases) It would be sensible to apply it. We've been using it and it works fine.

### Braking with Power Off

There are [two types of brakes](https://github.com/adrianblakey/slot-car-ecom/wiki/Braking):

1. Controller braking.
1. Motor braking.

Motor braking has to have the mcu energized so the mcu can turn on the coils to short them. Controller braking works by the controller shorting the power circuit making the motor a generator. Brushless motors are very efficient and do not generate a lot of drag. Subjectively, 12 magnet motors brake better than 6 magnet motors, and motors with stronger magnets brake better.

If we could keep some power on to the mcu after track power goes away, we could still have brakes. Therefore we've been prototyping putting capacitors of different values in the power circuit of a Remora. Unfortunately, the people who've tried it don't like the drivability - although the jury is still out. The other downside is there is a very short period of time needed when power comes on to charge the capacitor (nothing is free). In a very competitive race this might not be worth the later gain, especially if when a car flys off the track as they did many times at the Worlds, a track call is made, negating any real advantage.

We've also tried setting ANALOG_MIN to some very low value - say 180 (1V) and setting DUTY_DRAG to say 20, the assumption here is that there is some residual power in the circuit as the power goes off, and as the voltage drops below 1V the drag brake gets invoked. Keep the ANALOG_MIN below 216 (1.2V) though so drag brake is not invoked suddenly on braking.

Some very recent motor testing - which we'll publish soon suggests that it's best to set analog_min to 0 - more to follow.

You’ll notice the [Latvian Board](https://www.latslot.lv/products/auto-brake-ecom) advertises power off braking. It's implemented by hardware and firmware. The firmware operation is similar to drag brakes. Down to about 5V brakes behaves as usual - the motor is a generator. At about 5V it shorts the coils (like drag brakes) and applies motor brakes. The mcu is provided current and voltage feedback to help it determine when to apply brakes. 

Power off (track calls) braking is facilitated by storing energy in a small capacitor in its power circuit. When the track power goes off some energy in this circuit continues to power the mcu which determines power is off and applies drag brakes. There’s also a very small (micro seconds) delay at startup in order to charge the capacitor, that you might notice getting off the line.

This capability may benefit you if it suits your driving style and the track. For example to get the best times on our local club track it needs to be driven hard by letting off for the corners but not applying brakes. 

Stopping the car “hard" on a track call might be more of a disadvantage than not. We’ve noticed that a lot of the track calls at last year's ISRA nationals were a result of cars (literally) flying off the track. Any sort of brakes are not a benefit to them :-) The cars still on the track that have conventional braking will continue to roll forward when the track power goes off until they run out of energy. The others will attempt to brake hard. Being able to roll forward might give you a slight advantage over a hard stop ...

### Remora 1.2

The 1.2 release has different fets from the 1.0 and the (unreleased design) 1.1. This replaces FETs Q4 and Q5-Q10 which were respectively an AlphaOmega AON7418 for reverse polarity protection, and the AllPower AP90N03Q for the phase FETs, with a Jiangsu JMSL0302AU. 

These have a superior operating characteristics to the previously used parts while having a similar footprint at a reasonable price.

We successfully tested a Remora 1.1 with the Toshiba TPN1R603PL, which has different pads and required a subtle change to the board. This part also carries a premium price which is hard to justify. The JMSL0302AU has very similar specs to the Toshiba at a much more reasonable price.

We tested this change with .8mm boards.

### Fet Comparison

| Part Number | Manufacturer | JLCPCB part number | $ Oct 2024 | Rdson max (mΩ) at VGS=10V | Rdson max (mΩ) at VGS=4.5V | Qg (10V)(nC) typ | notes
| ----------- | ------------ | ------------------ | ---------- | ------------------------- | -------------------------- | ---------------- | -------------------------------------- | 
| AP90N03Q | Allpower | C2828593 | 0.1849 | 4.2 | 7 | 42 | Original output mosfets |
| AON7418 | AlphaOmega | C74384 | 0.5889 | 1.7 | 2.8 | 65 | Original reverse polarity mosfet |
| TPN1R603PL | Toshiba | C141548 | 0.7715  |  1.6 | 2.5 | 41 | Remora 1.1 output & reverse polarity |
| JMSL0302AU | Jiangsu | C2890409 | 0.2789 | 1.5 | 2.9 | 39 | Remora 1.2 alternative to Toshiba |


We base our parts selection on cost/performance. You can see from the above that the original output mosfets were inexpensive - offering excellent cost/performance. We did an interim switch to the Toshiba parts for the unreleased Remora 1.1 - but you can see it's a 500% cost increase. We have settled on the Jiangsu fets as an optimal cost/performance solution and replaced the output fets and the reverse protection fet (7) with this in the design. 

### About the MidAmerica board

This board is very similar to the Remora1 we produced. It runs the same firmware that can be updated using the WiFi link. It has the same parts as the Remora1 and is fabricated from the same design files that are distributed here. It only differs in perhaps 3 ways, namely:

1. The pads are gold :-).  
1. The board is slightly thicker. (our first Remora 1.0's were 1mm, we made the 1.2 with .8mm thick boards).  
1. It's red not green and has the MidAmerica logo on it not the AART/Remora1. 
1. The firmware is slightly out-of-date - but not enough to cause you any issues. You'll need a WiFi link to update it.

# Information

This is where you can find out everything about the Remora1 slot car brushless motor, eCom.

If you are new to this try: [Getting Started](https://github.com/adrianblakey/slot-car-ecom/wiki/Getting-Started)

If you want to know [the details ...](https://github.com/adrianblakey/slot-car-ecom/wiki/The-(Devil-is-in)-Details)

The best place to get information is [Discord](https://discord.gg/7V5UPWzVCH).

If you want to purchase one, you now have several options:

1. [Won-O-Won](https://www.won-o-won.co.uk/)
1. [MidAmerica](https://slotcarstore.net/pages/Remora-ESC-Board-For-Brushless-Motors-Up-To-22000KV-(Drag-Strip-Safe)-W139868.html)
1. [ABSlotSport](https://abslotsport.biz/page15.html)
1. [Do-slot](https://doslot.de/Shop/product_info.php?info=p6252_remora-esc-e-com-chip--ohne-zubehoer-.html)
1. RedFox :-)
1. [Our site](https://aart.dev).