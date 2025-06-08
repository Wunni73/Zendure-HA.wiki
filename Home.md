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
- > EDIT <

Diesen Text einfügen:



font:
  
    # gfonts://family[@weight]
  - file: "gfonts://Roboto"
    id: roboto_20
    size: 20



danach noch auf INSTALL (es Dauer 10 Minuten bis alles installiert ist )

Fertig !!
