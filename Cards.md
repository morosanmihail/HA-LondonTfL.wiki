# HASL Departure Card

## RECENT UPDATE (18th of January 2025)

A recent change to HASL Departure cards has resulted in it not showing HA-LondonTfL options when creating the card via the UI editor.
You can override this by filling in the entity manually in YAML editing mode.

## Info

Recently added, but not thoroughly tested, is support for the [HASL Departure Lovelace Card](https://github.com/hasl-sensor/lovelace-hasl-departure-card).

![Example of HASL Card](https://github.com/morosanmihail/HA-LondonTfL/blob/main/images/hasl_card.png?raw=true)

## Current 3.2.0+ Code sample

```
type: custom:hasl4-departure-card
entity: sensor.london_tfl_dlr_940gzzdlrvc_2
title: ""
show_entity_name: true
show_header: true
show_icon: true
show_departures: true
direction: 0
max_departures: 5
hide_departed: true
show_departed_offeset: 5
show_updated: true
tap_action: info
```

## Pre 3.2.0 Code sample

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

# Upcoming Media Card

Also available is support for the Upcoming Media card.
Random, yes, but it works as a decent visualiser of all upcoming times.

![Example of Upcoming Media Card](https://github.com/morosanmihail/HA-LondonTfL/blob/main/images/upcoming_media_2.png?raw=true)

## Code sample

For reference, this also uses `card-mod` to make it look slightly nicer with the less information provided.

```
entity: sensor.london_tfl_jubilee_940gzzlucyf
image_style: fanart
max: 3
title: TFL
type: custom:upcoming-media-card
clock: 24
box_shadows: false
border_color: none
title_size: small
line1_size: little
card_mod:
  style: |
    .type-custom-upcoming-media-card {
      background: none !important;
      box-shadow: none !important;
    }

    .type-custom-upcoming-media-card > div {
      padding: 0px !important;
    }

    .lond_fanart {
      border-radius: var(--ha-card-border-radius, 4px);
      background-color: rgb(100, 100, 100);
      background-blend-mode: multiply;
      height: 80px;
    }

    .lond_fan_fanart {
      background: none !important;
      box-shadow: none !important;
    }
```