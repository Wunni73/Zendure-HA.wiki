Welcome to the Zendure-HA wiki!
 
Bluetooth proxy for Zendure.

Bedienungsanleitung für einen Bluetooth Repeater.
als 1 einen ESP32 Bestellen ([ESP32 C3 Display](https://www.amazon.de/dp/B0DYV1TJQS?ref=ppx_yo2ov_dt_b_fed_asin_title&th=1)).
Dan am PC anstecken und den [Link](https://esphome.io/projects/?type=bluetooth) im Crome Browser Öffnen.
- Bluetooth Proxy und Generic ESP32 anhaken.
- Connect .
und Installieren.

Wenn ESPHome installiert ist, noch das WLAN einrichten.

Fertig.

Home Assistant:
New Device einrichten > OK < drücken und das war es.


Wenn man ihn im Home Assistant einrichten will oder fein Tuning.
Add-ons - ESPHome Device Builder  Instalieren 
ESPHome Builder öffnen und  +New Device
es taucht euer ESP auf.
> EDIT <

Diesen Text einfügen:


substitutions:
  name: esp32-bluetooth-proxy-xxxxxx # Name deines ESP32
  friendly_name: Bluetooth Proxy     # Bezeichnung
packages:
  esphome.bluetooth-proxy: github://esphome/bluetooth-proxies/esp32-generic/esp32-generic-c3.yaml@main
esphome:
  name: ${name}
  name_add_mac_suffix: false
  friendly_name: ${friendly_name}
api:
  encryption:
    key: xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx

wifi:
  ssid: !secret wifi_ssid
  password: !secret wifi_password

# Example configuration entry OLED
i2c:
  sda: GPIO5
  scl: GPIO6
  scan: false

# Various ways to configure fonts
font:
  
    # gfonts://family[@weight]
  - file: "gfonts://Roboto"
    id: roboto_20
    size: 20

  - file:
      type: gfonts
      family: Roboto
      weight: 900
    id: roboto_16
    size: 16

  - file: "gfonts://Material+Symbols+Outlined"
    id: icons_40
    size: 40
    glyphs: 
      - "\U0000e1aa" # mid-bluetooth
      - "\U0000e1a3" # Battery
  - file:
      type: gfonts
      family: Roboto
    id: roboto_european_core
    size: 16
    glyphsets:
      - GF_Latin_Core
      - GF_Greek_Core
      - GF_Cyrillic_Core

  - file: "https://github.com/IdreesInc/Monocraft/releases/download/v3.0/Monocraft.ttf"
    id: web_font
    size: 20
  - file:
      url: "https://github.com/IdreesInc/Monocraft/releases/download/v3.0/Monocraft.ttf"
      type: web
    id: web_font2
    size: 24

display:                           # Display Config 
  - platform: ssd1306_i2c
    model: "SSD1306 72x40"
    reset_pin: GPIO0
    address: 0x3C
    lambda: |-
      it.print(0, 0, id(icons_40), "\U0000e1a3\U0000e1aa");

status_led:                        # LED Config false > ON true > Off
  pin:
    number: GPIO8
    inverted: false


danach noch auf INSTALL (es Dauer 10 Minuten bis alles installiert ist )

Fertig !!
