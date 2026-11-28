# arctic-fan-control

Linux control for the ARCTIC 10-port PWM fan controller (USB `3904:f001`): a kernel driver plus a small
daemon that speeds the fans up with GPU temperature. Written for passive datacenter GPUs (Tesla P100s) in a
desktop case, where the case fans are the only cooling the cards get.

| File | What it is |
| --- | --- |
| `arctic-driver/` | hwmon driver: each channel's RPM and PWM under `/sys/class/hwmon`; DKMS config so it rebuilds on kernel updates |
| `fanctl` | Control script and daemon: GPU temperature curve, channel names, fixed speeds |
| `fanctl.service` | systemd unit that runs `fanctl daemon` |
| `llm-fans` | Sets the motherboard fans to Max or Auto (skips the ARCTIC controller) |

## Install

```bash
git clone https://github.com/cfscewed/arctic-fan-control ~/arctic-fan-control
cd ~/arctic-fan-control

# driver (skip if `modinfo arctic_fan_controller` already finds one)
sudo apt install -y dkms linux-headers-$(uname -r)
sudo cp -r arctic-driver /usr/src/arctic-fan-controller-1.0
sudo dkms add -m arctic-fan-controller -v 1.0
sudo dkms install -m arctic-fan-controller -v 1.0
sudo modprobe arctic_fan_controller
echo arctic_fan_controller | sudo tee /etc/modules-load.d/arctic.conf

# daemon and scripts
sudo install -m 755 fanctl llm-fans /usr/local/bin/
sudo cp fanctl.service /etc/systemd/system/
sudo systemctl daemon-reload && sudo systemctl enable --now fanctl
fanctl detect
```

## Use

```bash
sudo fanctl name 1 "GPU intake"   # channels named Unused are hidden in llm-dashboard
sudo fanctl set 2 80              # hold a channel at 80 %
sudo fanctl set 2 auto            # back to the temperature curve
sudo llm-fans max                 # motherboard fans to full; llm-fans auto restores them
```

Auto channels run from 25 % at 45 °C or below up to 100 % at 75 °C (hottest GPU, read with `nvidia-smi`
every 2 s), ramping up fast and down slowly; with no GPU reading they run at 100 %. Change the curve in
`/etc/fanctl.json` (`min_pct`, `max_pct`, `temp_low`, `temp_high`); the daemon reloads it on its own.
The daemon writes its state to `/run/fanctl/state.json`, which
[llm-dashboard](https://github.com/cfscewed/llm-dashboard) shows as a Fans card.

## License

The driver (`arctic-driver/arctic_fan_controller.c`) is GPL-2.0-or-later, as stated in its header.
