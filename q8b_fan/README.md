[RU](README.ru.md) | **EN**

# Radxa Dragon Q8B — Fan Controller

Software thermal controller for the Radxa Dragon Q8B (Qualcomm SC8280XP), written in C as an alternative to the stock ADSP fan control algorithm.

Uses Linux thermal zones (`/sys/class/thermal`) and the `radxa_svc_glink` interface (`/sys/class/hwmon`). No kernel or ADSP firmware modifications are required.

## Architecture

- PI controller with anti-windup and PWM slew-rate limiting.
- Feedback from the maximum CPU/GPU/NPU temperature.
- Sliding-window maximum followed by exponential filtering.
- State machine: `OFF`, `PI`, `PROTECT`.
- Startup boost and two independent fan stop criteria.
- Independent thermal supervisor using unfiltered sensor readings.
- Separate watchdog process with a 15 s timeout.
- Exclusive fan control via `flock`; PWM and ADSP mode readback verification.
- Configuration reload via SIGHUP with PI integral adjustment.

Normal shutdown restores ADSP automatic control (`pwm1_enable=2`). Critical errors trigger an attempt to restore it.

## Control parameters

| Parameter | Default |
|---|---:|
| Setpoint | 50 °C |
| Activation confirmation | 5 s |
| Sample interval | 1 s |
| Envelope window | 2 s |
| Filter τ | 5 s |
| Kp | 12 |
| Ki | 0.10 |
| PWM start / hold / max | 160 / 100 / 255 |
| Startup boost | 1.2 s |
| PWM slew rate up/down | 30 / 8 PWM units/s |

The controller enters PI from OFF after `Tfeedback ≥ Tset` for `on_confirm_s` continuously (0–60 s; 0 means immediate activation). A drop below setpoint resets the timer. PROTECT bypasses this delay.

The controller enters OFF when either condition holds continuously:

- `Tfeedback ≤ Tset − 1.5°C` for 15 s;
- `PWM = PWMhold` and `Tfeedback ≤ Tset − 1.5°C` for 60 s after startup boost.

With these defaults, the second stop criterion is effectively inactive: the first criterion has the same temperature threshold and a shorter confirmation time.

All parameters are configurable in [q8b-fan.conf](q8b-fan.conf).

## Thermal protection

| CPU | GPU | NPU | MEM | PMIC | VBAT |
|---:|---:|---:|---:|---:|---:|
| 75 °C | 75 °C | 75 °C | 80 °C | 85 °C | 65 °C |

During operation, PROTECT applies `pwm_max` directly, bypassing the PI controller and slew-rate limiter. Recovery hysteresis is 5 °C; all protected groups must remain within their recovery limits for 60 s. A fault during startup preflight prevents the controller from taking over normal operation.

These are configurable software supervisor thresholds, not manufacturer-specified thermal limits. Native platform thermal protection remains unchanged.

## Platform-specific notes

- **PMC8280C:** excluded from the software supervisor. Observed 37/88 °C readings are consistent with threshold-based temperature estimation in the `qcom-spmi-temp-alarm` driver without a temperature ADC. The zone remains in diagnostic CSV and `sensors`, but is omitted from `--probe`.
- **ADSP:** brief periodic fan pulses may occur even at PWM=0.
- **Tachometer:** RPM feedback is unavailable. Determine `pwm_start` and `pwm_hold` experimentally.

## Build & install

```bash
git clone https://github.com/vladisUl/Radxa_Q8B_add_ons.git
cd Radxa_Q8B_add_ons/q8b_fan

gcc -std=c11 -O2 -Wall -Wextra -Werror q8b-fan.c -lm -o q8b-fan
```

Initial installation (as root):

```bash
install -m 755 q8b-fan /usr/local/sbin/q8b-fan
install -m 644 q8b-fan.conf /etc/q8b-fan.conf
install -m 644 q8b-fan.service /etc/systemd/system/

systemctl daemon-reload
systemctl enable --now q8b-fan
```

## CLI

| Command | Purpose |
|---|---|
| `q8b-fan --probe` | Inspect sensors and hwmon |
| `q8b-fan --run [CONFIG]` | Manual operation |
| `q8b-fan --calibrate [CONFIG]` | PWM calibration |
| `q8b-fan --restore` | Restore ADSP automatic control |
| `--record` | Enable diagnostic CSV for run or calibration |

Manual operation, calibration and restore require the service to be stopped. Control commands require root. The default configuration path is `/etc/q8b-fan.conf`.

## Configuration & diagnostics

```bash
nano /etc/q8b-fan.conf
systemctl reload q8b-fan
journalctl -u q8b-fan -f
```

Event log: `/var/log/q8b-fan/events.log`

CSV (`--record`): all discovered thermal zones, PI parameters, PWM command/readback, state, timers and CPU frequencies. Periodic CSV recording is disabled by default.

## Compatibility

Developed and tested on Radxa Dragon Q8B (SC8280XP) with the `radxa_svc_glink` driver.

When upgrading, preserve the local `/etc/q8b-fan.conf` and stop the service before replacing the binary. Restart the service after installation.
