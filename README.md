# Liu 2.4 - Thermolysis Controller for Flipper Zero

**IMPORTANT: For educational purposes only. This is experimental electronics equipment.**

## What's Fixed in This Version

### Critical Crash Fixes
- ✅ Fixed crash when pressing Back from any menu (nav callbacks now properly stop treatment and LED)
- ✅ Fixed crash during treatment (improved timer callback mutex handling)
- ✅ Added proper cleanup on navigation (treatment stops, LEDs turn off)
- ✅ Fixed VIEW_NONE constant issue (now uses proper 0xFFFFFFFF value)

### Features
- 🎵 Unique experimental startup sound ("strange lullaby from another dimension")
- 🎵 6 distinct treatment completion sounds per preset
- 🎵 Exit melody
- 💡 LED animations with preset-specific colors
- 📊 Countdown timer (toggle with Left/Right on Timer page)
- 📈 Treatment tally with bar graph summary
- ⚡ Vibration synced to each pulse
- 🎛️ Settings: Sound, Vibration, LED brightness, Auto-return, Hardware toggle

## Build Instructions

### Windows (PC)
1. Install Python from https://www.python.org/downloads/
   - ⚠️ IMPORTANT: Check "Add Python to PATH" during installation!
2. Install ufbt: `pip install ufbt`
3. Extract this package
4. Double-click `BUILD_PC.bat` OR run: `python -m ufbt`
5. FAP file will be in `dist/liu_controller.fap`

### Mac
1. Install Python 3 (should be pre-installed on modern Macs)
2. Install ufbt: `pip3 install ufbt`
3. Extract this package
4. Make script executable: `chmod +x BUILD_MAC.sh`
5. Run: `./BUILD_MAC.sh` OR `python3 -m ufbt`
6. FAP file will be in `dist/liu_controller.fap`

### Linux
Same as Mac instructions, use `python3 -m ufbt`

## Hardware Setup

### Flipper Zero GPIO Connections
```
AD9833 Signal Generator:
  VCC   → Flipper Pin 9 (3.3V)
  DGND  → Flipper Pin 18 (GND)
  SDATA → Flipper Pin 2 (MOSI/PA7)
  SCLK  → Flipper Pin 4 (SCK/PB3)
  FSYNC → Flipper Pin 6 (CS/PC3)
  AGND  → LM386 Amp GND
  OUT   → LM386 Amp Input

LM386 Amplifier:
  IN    → AD9833 OUT
  GND   → AD9833 AGND + 9V Battery (-)
  VCC   → 9V Battery (+)
  OUT   → Probe needle
  GND   → Return electrode

Optional INA219 Current Sensor:
  SDA   → Flipper Pin 15 (SDA/PC1)
  SCL   → Flipper Pin 16 (SCL/PC0)
  VCC   → Flipper 3.3V
  GND   → Flipper GND
  IN+   → LM386 Output
  IN-   → LM386 GND
  OUT+  → Probe needle
  OUT-  → Return electrode
```

### Safety Notes
⚠️ **IMPORTANT SAFETY INFORMATION:**
- Start with LM386 potentiometer at MINIMUM
- Test on wet sponge first, NOT skin
- Use multimeter to verify current levels (2-5mA typical)
- Add 100mA resettable fuse before probe for protection
- Never exceed 7mA without experience
- Discontinue if you feel discomfort

## Usage

### Treatment Presets
1. **Sensitive** (10kHz, 30ms) - Pink LED - Gentle for sensitive areas
2. **Standard** (13.56kHz, 20ms) - Cyan LED - Normal use
3. **MultiPulse** (13.56kHz, 3ms × 5) - Blue LED - Multiple pulses
4. **PicoFlash** (13.56kHz, 2ms) - Yellow LED - Very short
5. **Flash** (13.56kHz, 5ms) - Green LED - Quick treatment
6. **Custom** (editable) - Purple LED - User-defined

### Controls

**Main Menu:**
- Up/Down: Navigate
- OK: Select
- Back: Exit app

**Treatment:**
- Up/Down: Scroll presets (loops)
- OK: Enter preset details / Start treatment
- In details: Left/Right adjust values
- During treatment: OK to pause

**Timer/Countdown:**
- Left/Right: Toggle Timer ↔ Countdown mode
- Countdown: Up/Down change digit, OK move to next digit
- Long OK: Start countdown / Reset

**Settings:**
- Sound: ON/OFF
- Vibration: ON/OFF  
- LED Brightness: Low/Medium/High
- Auto-return: Return to menu after treatment
- Freq Step: 100Hz or 1kHz adjustment
- Hardware: Toggle AD9833 output

## What's Next?

Future features under consideration:
- INA219 real-time current/voltage monitoring
- Probe continuity test mode
- Save/load sessions to SD card
- Custom preset name editor
- Export tally to CSV
- Adjustable fuse limit (3/5/7/10mA)

## Troubleshooting

**"Python not found"**
- Install Python and make sure "Add to PATH" was checked
- Restart terminal/command prompt after installing

**Build fails with "ufbt not found"**
- Run: `pip install ufbt` (Windows) or `pip3 install ufbt` (Mac/Linux)

**App crashes on startup**
- This version should fix the crashes - reflash with this .fap
- Make sure you're using the latest file from this build

**No sound/LED**
- Check Settings → Sound/Vibration are ON
- Check Settings → LED Brightness is not Low (or adjust)

**Treatment runs forever**
- This should be fixed in this version
- If multi-pulse still has issues, try single pulse presets

**Hardware: N/A showing**
- Normal if nothing connected
- Toggle Settings → Hardware to "Connected" when you wire up AD9833

## Credits

Liu Thermolysis Controller v2.4
- Experimental device for educational exploration
- Uses Flipper Zero GPIO, AD9833 DDS, and LM386 amp
- Not for production medical use

---

**Need help?** Check the Flipper Zero forums or Discord for community support.
