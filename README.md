Just saving a modified version of original acer-wmi.c in linux kernel. This supports my gaming laptop PHN16-73 93Y5.

It adds fan controls and battery charge limit.. I didn't fork linuwu-sense because it literally made my previous laptop spark. That's why I directly copied from the original acer-wmi and chose to modify it myself.

```
battery_charge_limit_status
echo 1 | sudo tee /sys/devices/platform/acer-wmi/predator_sense/battery_limiter

cpu_speed,gpu_speed
echo 90,20 | sudo tee /sys/devices/platform/acer-wmi/predator_sense/fan_speed
```