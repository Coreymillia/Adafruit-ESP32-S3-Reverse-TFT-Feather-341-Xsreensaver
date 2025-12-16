# 341 XScreenSaver Effects - ESP32-S3 Reverse TFT Feather

A complete port of 341 XScreenSaver visual effects to the **Adafruit ESP32-S3 Reverse TFT Feather** using PlatformIO and Arduino framework.

## 🚀 Features

- **341 Visual Effects** - Complete XScreenSaver collection ported from CYD/M5 versions
- **Full Screen Display** - Proper ST7789 controller initialization for complete screen usage
- **Button Controls** - Physical button navigation through effects
- **Auto-Cycling** - Effects automatically advance every 30 seconds
- **Memory Optimized** - Efficient use of ESP32-S3 resources (20.6% RAM, 44% Flash)

## 🖥️ Hardware Requirements

- **Adafruit ESP32-S3 Reverse TFT Feather**
  - 240×135 IPS TFT display (ST7789 controller)
  - ESP32-S3 microcontroller (240MHz, 320KB RAM, 4MB Flash)
  - Built-in buttons (Boot, GPIO1, GPIO2)
  - USB-C programming interface

## 🎮 Controls

- **Boot Button (GPIO 0):** Cycle to next effect
- **GPIO 1 Button:** Toggle auto-cycling on/off
- **GPIO 2 Button:** Previous effect (does not work)
- **Auto-advance:** Effects change automatically every 30 seconds (when enabled)

## 📁 Project Structure

```
ScreenFix/
├── src/
│   └── main.cpp          # Complete firmware with all 341 effects
├── platformio.ini        # PlatformIO configuration
└── README.md            # This file
```

## 🔧 Installation

### Prerequisites
- [PlatformIO](https://platformio.org/) installed
- Adafruit ESP32-S3 Reverse TFT Feather hardware

### Building & Flashing
1. Clone this repository
2. Open in PlatformIO
3. Build the project: `pio run`
4. Put device in bootloader mode (hold BOOT + press RESET + release BOOT)
5. Flash: `pio run --target upload`

## ⚙️ Technical Details

### Display Configuration
- **Controller:** ST7789 (240×320 memory, 240×135 visible)
- **Initialization:** `tft.init(240, 320)` - **Critical for full screen usage!**
- **Rotation:** `setRotation(3)` for proper orientation
- **Backlight:** GPIO 45 (auto-managed)

### Key Technical Achievement
This project solves the common "center window trap" issue with ST7789 displays by:
1. **Initializing with full controller resolution** (240×320)
2. **Using complete address window** instead of library's automatic cropping
3. **Proper compatibility layer** preserving all original effect code

### Memory Usage
- **RAM:** 67,524 bytes (20.6% of 320KB)
- **Flash:** 634,761 bytes (44.0% of 1.44MB)
- **Effects:** 23,776 lines of code with 341 unique visual effects

## 🎨 Effects Included

Complete XScreenSaver collection including:
- **Classic:** Matrix Rain, Starfield, Plasma, Fire
- **Fractals:** Mandelbrot, Julia Sets, Sierpinski Triangle
- **3D:** Rotating Cube, Tunnel Vision, Torus
- **Particle Systems:** Fireworks, Rain, Swarms
- **Mathematical:** Lissajous Curves, Spirals, Waves
- **And 320+ more stunning visual effects!**

## 🔍 Troubleshooting

### Common Issues
- **Blank/center-only display:** Ensure `tft.init(240, 320)` not `tft.init(240, 135)`
- **Upload failures:** Use bootloader mode (BOOT + RESET procedure)
- **Effects not cycling:** Check button connections and auto-cycle setting

### Serial Debug
Connect serial monitor at 115200 baud for diagnostic output:
- Display dimensions confirmation
- Effect switching feedback
- Memory usage stats

## 📖 Development History

This project evolved from multiple attempts to get full-screen display working:
1. **Initial version** - Trapped in center window due to library limitations
2. **Rotation tests** - Confirmed hardware was working but display area limited  
3. **Address window discovery** - Found library was auto-cropping to 240×135
4. **Final breakthrough** - Full controller initialization unlocked complete screen

## 🏗️ Building From Source

The firmware uses a compatibility layer that preserves all original XScreenSaver effect code:

```cpp
// All original gfx-> calls work unchanged
class GFXCompatibility {
  // Maps effect calls to ESP32-S3 TFT functions
  void fillScreen(uint16_t color) { tft.fillScreen(color); }
  void drawPixel(int16_t x, int16_t y, uint16_t color) { tft.drawPixel(x, y, color); }
  // ... complete graphics API mapping
};
```

This approach allowed mechanical conversion of 341 effects with zero code changes to the effect algorithms.

## 📜 License
With a specific NO porting to windows clause. 
This project ports existing XScreenSaver effects to modern embedded hardware. Original XScreenSaver code by Jamie Zawinski and contributors. Hardware adaptation and ESP32-S3 port by this project. 
## 🙏 Acknowledgments

- **XScreenSaver** - Original effect algorithms by Jamie Zawinski
- **Adafruit** - ESP32-S3 Reverse TFT Feather hardware and libraries
- **PlatformIO** - Development environment and build system
- **Arduino-ESP32** - Framework and ST7789 display drivers

## 🎯 Success Metrics

- ✅ **341 effects ported** and running smoothly
- ✅ **Full screen utilization** - no more center window limitation
- ✅ **Stable operation** - efficient memory usage with room for expansion
- ✅ **Intuitive controls** - simple button interface
- ✅ **Professional quality** - ready for deployment or further development

---

*Created December 16, 2025 - A complete ESP32-S3 visual effects showcase!*
