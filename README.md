# QIDI Plus4 Klipper Configuration

This repository contains the Klipper configuration for my QIDI Plus4 3D printer.

## Printer Specifications
- **Model**: QIDI Plus4 V1.0.0
- **Kinematics**: CoreXY
- **Build Volume**: 307x325x285mm
- **MCU**: Dual MCU setup (GD32)
- **Stepper Drivers**: TMC2240 (X/Y), TMC2209 (Z/Z1/Extruder)
- **Probe**: Smart Effector
- **Extruder**: Direct drive with MAX6675 thermocouple

## Configuration Files

### Main Configuration
- `printer.cfg` - Main printer configuration
- `moonraker.conf` - Moonraker API configuration
- `fluidd.cfg` - Fluidd web interface settings

### Macros & Features
- `gcode_macro.cfg` - Custom G-code macros
- `KAMP_Settings.cfg` - Klipper Adaptive Meshing & Purging
- `plr.cfg` - Power loss recovery
- `time_update.cfg` - Time-based updates
- `timelapse.cfg` - Timelapse recording

### Hardware Configuration
- `box.cfg` - Additional hardware configurations
- `webcam.txt` - Webcam/camera settings

## Features
- ✅ Input shaper calibration (X: 52.2Hz ZV, Y: 39.8Hz ZV)
- ✅ 9x9 bed mesh leveling
- ✅ Z-tilt adjustment for dual Z motors
- ✅ Adaptive meshing and purging (KAMP)
- ✅ Exclude objects support
- ✅ Pressure advance configured
- ✅ Chamber heating with thermal protection
- ✅ Filament runout detection
- ✅ Power loss recovery
- ✅ Timelapse support

## Camera Setup
**Issue Fixed**: Camera device was switching between `/dev/video3` and `/dev/video5`

**Solution**: Using persistent device path:
```
/dev/v4l/by-id/usb-SYX-231020-J_HD_Camera-video-index0
```

## Notes
- Automatic backups are created with timestamp format: `printer-YYYYMMDD_HHMMSS.cfg`
- Backup files are excluded from git via `.gitignore`
- Always test changes carefully before committing

## Maintenance
- Regular firmware updates via Moonraker
- Input shaper recalibration after mechanical changes
- PID tuning after hotend/bed maintenance

---
**Owner**: Christos Ploutarchou  
**Email**: cploutarchou@gmail.com  
**Last Updated**: February 7, 2026
