# Using HASL Departure Card

Recently added, but not thoroughly tested, is support for the [HASL Departure Lovelace Card](https://github.com/hasl-sensor/lovelace-hasl-departure-card).

![Example of HASL Card](https://github.com/morosanmihail/HA-LondonTfL/blob/main/images/hasl_card.png?raw=true)

## Code sample

```
type: custom:hasl-departure-card
header: false
departures: true
deviations: false
timeleft: true
updated: false
name: Departures
adjust_times: false
hide_departed: false
language: en-EN
entities:
  - sensor.london_tfl_dlr_940gzzdlrvc
```