All taken in demo mode with synthetic station data, in German. The rain radar shows real DWD data.

The dashboard has two designs for the same data. You choose which one visitors see on the admin page, under Erscheinungsbild/Appearance.

- [Klassisch/Classic](#klassischclassic)
- [Himmel](#himmel)

## Klassisch/Classic

The default: a card dashboard, in German and English.

**Übersicht/Overview:** current conditions, the 5-day forecast and one card per sensor.

![Overview screen showing an alert banner, the outdoor temperature, a 5-day forecast and cards for wind, rain, lightning, pressure, humidity, sun and moon](https://raw.githubusercontent.com/wiki/0xvisualiris/ecowitt-weather-dashboard/images/classic/overview.png)

**Verlauf/History:** a week of temperature, with the all-time records below.

![History screen with a temperature chart for one week, metric and range pickers, a CSV export button and a table of records](https://raw.githubusercontent.com/wiki/0xvisualiris/ecowitt-weather-dashboard/images/classic/history.png)

**Details:** one measurement in depth.

![Details screen for temperature with a 24-hour chart, today's values, records and sensor info](https://raw.githubusercontent.com/wiki/0xvisualiris/ecowitt-weather-dashboard/images/classic/details.png)

**Regenradar/Rain radar:** DWD radar on a map of Germany, with the two-hour loop controls.

![Rain radar screen showing rain over a map of Germany with city labels, a play button, a time slider and a rain-rate legend](https://raw.githubusercontent.com/wiki/0xvisualiris/ecowitt-weather-dashboard/images/classic/radar.png)

**Warnungen/Alerts:** the current state of each alert rule and the history.

![Alerts screen listing five alert rules, one of them active, next to the alert history](https://raw.githubusercontent.com/wiki/0xvisualiris/ecowitt-weather-dashboard/images/classic/alerts.png)

**Einstellungen/Settings:** units and language, chosen per visitor.

![Settings screen with pickers for temperature, wind speed, pressure and rain units and the interface language](https://raw.githubusercontent.com/wiki/0xvisualiris/ecowitt-weather-dashboard/images/classic/settings.png)

**Admin page:** the top of the settings page behind the admin login, with the design switch under Erscheinungsbild.

![Admin settings page with cards for two-factor authentication, appearance with the choice between Klassisch and Himmel, Home Assistant and forecast](https://raw.githubusercontent.com/wiki/0xvisualiris/ecowitt-weather-dashboard/images/classic/admin.png)

**On a phone:**

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/0xvisualiris/ecowitt-weather-dashboard/images/classic/overview-phone.png" width="300" alt="Overview screen on a phone, showing an alert banner, the outdoor temperature and the 5-day forecast">
  &nbsp;&nbsp;
  <img src="https://raw.githubusercontent.com/wiki/0xvisualiris/ecowitt-weather-dashboard/images/classic/radar-phone.png" width="300" alt="Rain radar screen on a phone, showing rain over a map of Germany with the loop controls below">
</p>

## Himmel

Draws the last 24 hours as a landscape whose ridge is the temperature, under a sky that follows the sun. German only. These were taken in the evening, so the sky is dark.

**Jetzt (now):** the last 24 hours as a landscape. Dragging across it moves through the day.

![Jetzt screen at night: a large temperature reading over a dark ridge line of the last 24 hours, with lightning marks, a lightning alert and a row of current measurements below](https://raw.githubusercontent.com/wiki/0xvisualiris/ecowitt-weather-dashboard/images/himmel/now.png)

**Verlauf (history):** a chart per measurement for day, week, month or year, with today's values, sensor info and records.

![Verlauf screen with a temperature line chart for one day, measurement and range pickers, a CSV button, today's values, sensor info and a table of records](https://raw.githubusercontent.com/wiki/0xvisualiris/ecowitt-weather-dashboard/images/himmel/history.png)

**Vorhersage (forecast):** the next three days hour by hour, then day by day.

![Vorhersage screen with a three-day temperature landscape under a day and night sky, weather symbols, rain-risk bars and a list of five days](https://raw.githubusercontent.com/wiki/0xvisualiris/ecowitt-weather-dashboard/images/himmel/forecast.png)

**Regenradar (rain radar):** DWD radar on a map of Germany, with the two-hour loop controls.

![Regenradar screen showing rain over a dark map of Germany with city labels, a play button, a time slider and a rain-rate legend](https://raw.githubusercontent.com/wiki/0xvisualiris/ecowitt-weather-dashboard/images/himmel/radar.png)

**Warnungen (alerts):** the current state of each alert rule and the history.

![Warnungen screen listing the alert rules and the alert history](https://raw.githubusercontent.com/wiki/0xvisualiris/ecowitt-weather-dashboard/images/himmel/alerts.png)

**Einstellungen (settings):** units, chosen per visitor.

![Einstellungen screen with pickers for temperature, wind speed, pressure and rain units](https://raw.githubusercontent.com/wiki/0xvisualiris/ecowitt-weather-dashboard/images/himmel/settings.png)

**Station verwalten (admin page):** the top of the page behind the admin login, with the design switch under Erscheinungsbild.

![Station verwalten page with the appearance section and its choice of design, followed by the Home Assistant section and a save button](https://raw.githubusercontent.com/wiki/0xvisualiris/ecowitt-weather-dashboard/images/himmel/admin.png)

**On a phone:**

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/0xvisualiris/ecowitt-weather-dashboard/images/himmel/phone-now.png" width="260" alt="Jetzt screen on a phone">
  &nbsp;
  <img src="https://raw.githubusercontent.com/wiki/0xvisualiris/ecowitt-weather-dashboard/images/himmel/phone-forecast.png" width="260" alt="Vorhersage screen on a phone, showing the hourly temperature landscape">
  &nbsp;
  <img src="https://raw.githubusercontent.com/wiki/0xvisualiris/ecowitt-weather-dashboard/images/himmel/phone-radar.png" width="260" alt="Regenradar screen on a phone, showing rain over a map of Germany with the loop controls below">
</p>
