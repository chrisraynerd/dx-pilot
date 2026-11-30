# Weather on the DX Pilot clock

The clock shows a larger weather symbol, rounded Celsius temperature and a short
condition such as Light rain or Overcast. Clear conditions use a sun or moon.
Seconds sit beneath the right edge of the main time. UTC/local time, date,
sunrise/sunset and the optional major-contest panel remain available.

DX Pilot uses [MET Norway](https://api.met.no/)'s
[Locationforecast](https://api.met.no/weatherapi/locationforecast/2.0/documentation)
hourly forecasts. These describe modelled conditions for the centre of the saved
Maidenhead grid, rather than measurements at the house. No weather account or API
key is needed. Changing the station grid changes the weather location after
saving and restarting.

Each device requests the forecast directly over verified HTTPS, identifying DX
Pilot and its website. Normal requests are spaced at least three hours apart,
with a small random delay and respect for the provider's cache/retry deadlines.
An initial request is staggered after startup and can take a few minutes while
other feeds load. Hourly readings then advance from a bounded saved forecast,
without another request every hour. A normal restart restores that cache.

Version 0.5.6 fixes an empty-cache problem in 0.5.5: an unsuccessful or interrupted
first download could leave weather blank behind a saved three-hour refresh timer.
Updating recognises this case and retries automatically; no factory reset or log
reimport is needed. Failed requests now use shorter, increasing retry intervals
(5, 15 and 30 minute base delays, plus a small random delay), while successful
requests retain the normal three-hour refresh. Provider cache and retry deadlines
can extend those waits. Restarts preserve the appropriate retry deadline and the
last error, rather than silently returning to an unexplained blank weather panel.

Weather data: MET Norway,
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). DX Pilot rounds
temperatures and maps forecast symbols into its own icons and short labels.
Attribution is under **Info > Sources** and in web setup, leaving room for the
larger icon on the clock. The provider's
[service terms](https://docs.api.met.no/doc/TermsOfService) apply.

Only a small selection of hourly readings is retained. Downloads and parsing are
bounded; no full forecast document or additional screen buffer is kept in RAM.
Requests share the network-memory guard with other downloads. Existing logs,
station/Wi-Fi settings and touch calibration are retained by an ordinary update.

Old readings are muted and marked Cached weather; unavailable or invalid data
does not become a false zero-degree temperature. Weather is independent of DXCC
alerts and propagation. Its status is also available in web setup. Support diagnostics retain the last
HTTP result, failed-attempt count and next attempt time.

The MET Norway weather panel has been physically checked on 2.8-inch ST7789 and
3.5-inch capacitive displays. The 3.5-inch resistive and 4-inch resistive weather
builds are compile-checked; their shared large-screen layout uses the same code.

The 0.5.6 recovery change was physically tested on a 2.8-inch ILI9341 display
with an existing 11,105-contact log summary. A real weather download, automatic
recovery of the empty 0.5.5 cache, restoration after restart, and retention of
station/Wi-Fi settings, calibration and log were checked. Other profiles share
this weather code and are compile/package checked for this patch.
