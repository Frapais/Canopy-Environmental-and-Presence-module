# Canopy firmware

[Canopy](https://github.com/Frapais/Canopy-Environmental-and-Presence-module) is a SprigStack environmental module
for the Sprig-C3: temperature, humidity, air quality (AQI, eCO₂, TVOC), ambient light and battery level, in Home
Assistant through ESPHome.

# Install or repair

Connect the Sprig-C3 to this computer with a USB-C cable and press the button below. Chrome or Edge on a desktop is
required. After installing, the same window lets you connect the Canopy to your Wi-Fi.

<esp-web-install-button manifest="firmware/canopy.manifest.json"></esp-web-install-button>

<script type="module" src="https://unpkg.com/esp-web-tools@10/dist/web/install-button.js?module"></script>

# Updates

Canopy units check this site for new firmware and show a **Firmware** update entity in Home Assistant. You can also
take control of the device in the ESPHome Device Builder, which imports
[`canopy.yaml`](https://github.com/Frapais/Canopy-Environmental-and-Presence-module/blob/main/Firmware/ESPHome/canopy.yaml)
so you can change anything you like.
