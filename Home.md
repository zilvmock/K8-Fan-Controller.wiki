# K8 Fan Controller – Wiki Home

Lightweight systemd service for the GMKtech K8 Plus mini PC that automatically adjusts fan speeds to keep temperatures safe while minimizing noise. It reads temperatures, maps them through a simple ramp, and writes PWM values via sysfs. On shutdown, it restores automatic fan control.

Status: Proof of Concept • Experimental

- Requirements:
  - Debian/Ubuntu
  - `python3`, `lm-sensors`, `logrotate`
  - PWM exposed via sysfs (the K8 Plus needs an it87-compatible module)
  - Kernel/pwm driver: see the [it87 kernel module](https://github.com/frankcrawford/it87)

## Quick Install

```
git clone https://github.com/zilvmock/K8-Fan-Controller.git && \
  cd K8-Fan-Controller && \
  chmod +x install.sh uninstall.sh && \
  sudo ./install.sh
```

If needed, edit `/etc/k8-fan-controller-config.toml` and run `k8fc reload`.

- Helpful commands: `k8fc status`, `k8fc log`, `k8fc reload`, `k8fc stop`.
- Uninstall: `sudo ./uninstall.sh` (removes service, config, logs, helper; restores fans to automatic).

## How It Works
- Periodically reads temperature sensors via `lm-sensors` (`sensors -j`).
- Computes target speeds per role (CPU/case) using a configurable ramp.
- Writes PWM through sysfs; respects change thresholds/intervals to avoid chatter.
- Restores automatic mode on shutdown or critical conditions.

## Documentation
- [Configuration & Concepts](Configuration-and-Concepts.md)

Use the sidebar for quick navigation.
