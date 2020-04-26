TO-DO:
-----
- Automate installation of systemd files during ```python setup.py install```
  - Or, have something like ```python -m hoplite --install-systemd``` to do it after install
- Hardware schematics and better notes
  - In progress, some updates at [[Hardware]]
- More configurables via the web interface
  - ~~Percentage, weight, or pints left estimate to right of fill bar~~
  - Preferred display units for temp (°C, °F) and weight (lb or kg) (will always use metric internally though)
  - Add/remove kegs/channels/modules/CO2 tanks, configure GPIO ports, set tare/offset values
  - Designate a channel as a CO2 channel, vs. a keg channel
- Python 3 compatibility (kind of done, it shouldn't crash at least)
- Web-based (REST, SOAP, etc.) API, for integration into other systems, and maybe to replace POSIX IPC
  - Partially done, read-only endpoints are working in the rest_api branch
  - Temperature and beer level history graphing via API and external software (Graphite?)
  - Maybe ship a sample script that grabs data, graphs via rrdtool, generates a web page
- Expanded weight dictionary stored in a separate config file, for better accuracy
  - Sizes by weight and manufacturer (Anheuser/Busch quarter barrel, Sam Adams half barrel, etc.)
  - Dictionary in external JSON/YAML file, loaded on startup
  - Fall back on hard-coded values with a warning if dictionary not present
- ~~Allow tare by channel, similar to calibration~~
- Rework reading HX711 modules
  - Upstream module was significantly improved, which fixes a lot of the issues I was seeing
  - Move the read function out into its own subprocess, similar to web interface
- Convert config to YAML?  Easier to read than JSON is...
- Investigate alternate weight data sources that are less janky than the HX711
  - NAU7802 https://www.nuvoton.com/resource-files/NAU7802%20Data%20Sheet%20V1.7.pdf


