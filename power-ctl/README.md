# power-ctl

`power_cut_detect.py` monitors mains power via GPIO (BCM 18) and, on power loss/return, orchestrates PC shutdown/WoL and Pi HDD spindown/reattach. It runs as a systemd service (`power-cut-detect.service`).

## HDD-dependent services (required)

Services that read/write `/mnt/hdd` must be stopped before HDD unmount/spindown and started after reattach. The script handles this via `HDD_SERVICES` in `power_cut_detect.py` (currently `nginx.service`, `sftpgo.service`; stop on spindown, start in reverse after mount).

To prevent these services from starting before the HDD is mounted on boot, add a systemd drop-in for each service on the Pi (`sudo systemctl edit <service>`), then `sudo systemctl daemon-reload`:

```ini
[Unit]
RequiresMountsFor=/mnt/hdd
After=mnt-hdd.mount
```

Apply to every HDD-dependent unit (at least `sftpgo.service`; `nginx.service` is fronting sftpgo and is also managed in `HDD_SERVICES` for clean shutdown behavior).

Notes:
- Do **not** add `BindsTo=mnt-hdd.mount` unless you intentionally want the service to stop on any mount stop/failure.
- Keep `HDD_SERVICES` in sync with the actual HDD-dependent unit names.
