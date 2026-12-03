# Quiet fan speed: findings and planned filter upgrade

Status as of 2026-12-02: **paused.** The firmware on `main` is on/off only.
The 25 kHz quiet-mode patch (`fan-toggle-25khz.patch`) is **not applied**,
because without a filter it stalls this fan at every partial speed (see
[Test results](#test-results)). The next step is the LC filter and Schottky
diode described below, then a re-test.

## Current circuit

| Ref  | Part | Notes |
|------|------|-------|
| U1   | Arduino Nano clone (CH340, ATmega328P, old bootloader) | D9 drives the fan |
| Q1   | onsemi TIP122G NPN Darlington, TO-220 | Low-side switch. Marked face toward you, leads down: 1 base, 2 collector, 3 emitter. The tab is the collector. |
| R1   | 1 kΩ, ¼ W | D9 to Q1 base. **Fitted 2026-12-02.** Before that, D9 went straight into the base, which can draw more than the pin's 40 mA absolute maximum. |
| D1   | Axial diode, silver band = cathode, part number unreadable (probably 1N400x) | Across the fan: anode at the collector, cathode at +12 V |
| FAN1 | HK FAN AB3010H12, 2-wire brushless, 12 V DC 0.15 A, 30 × 30 × 10 mm | Red to +12 V, black switched by Q1 |

```
+12V ──┬──────────────┐
       │              │ (band)
     FAN1            D1
       │              │
   fan black ─────────┘   (dark-blue jumper h29 → h27)
       │
   collector
       │
   Q1 TIP122 ── base ── R1 1kΩ ── D9
       │
      0V  (shared with Nano GND)
```

Breadboard (lower block f–j): Q1 in groups 28/27/26 (base/collector/emitter).
Fan black in j29, joined to the collector by the dark-blue jumper h29 → h27.
D1 runs from group 27 (unbanded end) to group 23 (banded end); j23 is
jumpered to the + rail. The gray jumper ties group 26 to the − rail. R1 sits
in the planned layout: the red D9 jumper moved to f25, and R1 from g25 to f28.

## Test results

Tested 2026-12-02 on the real fan, with no filter fitted. The test firmware
used the same Timer1 phase-correct PWM as the patch. Every partial speed
started with a 1 s kick at 100%.

| PWM frequency | Duty | Result | Sound |
|---|---|---|---|
| 25 kHz (the patch) | 50%, no kick | Twitches, never starts | — |
| 25 kHz | 50% / 70% / 90% | Spins up on the kick, then stalls | Whine at 90% |
| 490 Hz (`analogWrite` default) | 50% | Stalls | Hum or whine |
| 30 Hz | 50% | Runs steadily, slower than full | Quieter than full, but adds a low flutter or tick |
| Any | 100% | Runs normally | Normal |

The firmware produced the intended waveforms, as its serial replies confirmed.
The cause is the fan: a 2-wire brushless fan has its own control chip, which
needs steady power. Chopped at 25 kHz or 490 Hz, it can't keep the motor
turning. At 30 Hz each on-phase is long enough to drive it, but the coasting
in between ticks. The fix is to give the fan a smooth, lower DC voltage. That
is the job of the filter below.

## Planned upgrade: LC filter + Schottky diode

The inductor, capacitor and diode form a simple step-down converter. The fan
sees a steady voltage of a bit under duty × 12 V, with no chopping. The 25 kHz
switching stays inaudible.

```
+12V ──┬──────────┬──────────────┐
       │          │+             │ (band)
     FAN1        C1             D1  Schottky, cathode to +12V
       │          │−             │
       └────┬─────┘              │
        fan black (grp 29)       │
            │                    │
            L1  ← replaces the dark-blue jumper
            │                    │
        collector (grp 27) ──────┘
            │
          Q1 TIP122 ── base ── R1 1kΩ ── D9
            │
           0V
```

### Parts

| Ref | Spec | Why |
|-----|------|-----|
| L1 | **1 mH** (470 µH also works), saturation current **≥ 0.5 A**, resistance **≤ ~2 Ω**. A radial drum-core power inductor. | Ripple current is about 0.12 A at 50% duty. The current rating covers the fan's start-up surge. Avoid small resistor-shaped "RF chokes", many of which are rated for only tens of mA. |
| C1 | **100–220 µF aluminium electrolytic, ≥ 25 V**, 105 °C, low-ESR if available | Ripple at the fan is tens of mV. 25 V gives twice the margin over 12 V. |
| D1 (swap) | **1N5819 Schottky** (40 V, 1 A), or ultrafast **UF4002–UF4007** | It conducts on every 25 kHz cycle. A 1N400x is too slow and causes current spikes. Avoid the 1N5817: its 20 V rating is too close to 12 V. |

L1 and C1 filter out anything above about 500 Hz, which is 50× below 25 kHz,
so the switching ripple is reduced roughly 2,500-fold.

### Where the parts go (power off first)

| Part | Action | Breadboard position |
|------|--------|---------------------|
| L1 | Replaces the dark-blue jumper | h29 → h27. Either way round. |
| C1 | Add | − lead (striped side) in i29 or g29; + lead to the lower + rail. **Check polarity: reversed, it can vent.** |
| D1 | Swap for the Schottky; same holes, same orientation | Unbanded end in group 27, banded end in group 23 |

After the change, group 29 is the fan's own black lead and group 27 is the
collector, with L1 between them. D1 already sits at the collector, which is
where the step-down converter needs it.

**Do not fit C1 without L1** (or the resistor in the fallback below). A
capacitor across the fan with nothing in series makes Q1 dump a large current
spike into it on every switching cycle.

### Fallback if no inductor is available: RC filter

Put a **10 Ω, 1 W** resistor where L1 would go (four 47 Ω ¼ W in parallel,
≈ 12 Ω, also work). Use a **220–470 µF, ≥ 25 V** capacitor for C1, placed the
same way. D1 can stay as it is. A simulation with the fan modelled as 80 Ω and
C1 = 470 µF gave:

| Duty | Fan voltage | Ripple | Resistor heat |
|------|-------------|--------|---------------|
| 100% | 9.9 V | — | 0.15 W |
| 50%  | 8.9 V | ~5 mV | 0.25 W |
| 20%  | 6.9 V | ~6 mV | 0.37 W |
| 15%  | 6.1 V | ~6 mV | 0.39 W |

The trade-off is that full speed drops from about 11.2 V to 9.9 V at the fan,
roughly 10–15% slower. The quiet duty lands around 15–25%, not 50%.

## Firmware changes once a filter is fitted

Apply the 25 kHz patch, then:

1. **Add a spin-up kick:** run at 100% for about 1 s when going from off to a
   partial speed. Small 12 V fans often need about 6–7 V to start, but keep
   running lower once spinning.
2. **Set `fanQuietPercent` from a re-test,** not the patch's 50%.
3. **Derive `pwmTop` from `F_CPU`,** e.g. `F_CPU / (2UL * 25000UL)` with a
   `static_assert`. The hard-coded 320 assumes 16 MHz.
4. **Update the docs:** `README.md` (the `q` command, `toggle-quiet`,
   `duty=` replies instead of `pwm=`), `docs/wiring.md`, the Makefile header,
   and the Mega examples (the patch's `#error` now rejects the Mega).

## Re-test checklist

With the filter fitted and the board running a build that accepts a duty
setting:

- [ ] Full (`1`) and off (`0`) still work. Full may be a little slower with the RC fallback.
- [ ] Find the lowest duty that **starts** the fan from a stop with no kick, and with the 1 s kick.
- [ ] Find the lowest duty that **keeps it running**, stepping down from 100%.
- [ ] Pick the quiet duty: no tick, whine or surging, and clearly quieter than full.
- [ ] After a few minutes at the quiet duty, Q1, L1 (or the resistor) and D1 are no more than warm to the touch.
