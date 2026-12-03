# HASL Departure Card

## Info

Given the developer's kindness, the [HASL Departure Lovelace Card](https://github.com/hasl-sensor/lovelace-hasl-departure-card) works with HA-LondonTfL!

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

## Example using line colours

<img width="961" height="600" alt="image" src="https://github.com/user-attachments/assets/50595f1b-2c45-4a62-9b1e-77b716af7f6a" />

You will need to install `card-mod` for this.

```
type: custom:hasl4-departure-card
title: ""
entities:
  - sensor.london_tfl_dlr_940gzzdlcgt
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
card_mod:
  style: |
    {% set c = state_attr(config.entities[0], 'line_colours') %}
    ha-card {
      border-left: 5px solid rgb(
        {{ c['r'] | int }},
        {{ c['g'] | int }},
        {{ c['b'] | int }}
      );
      border-radius: 10px;
      overflow: hidden;
    }
    .line-icon {
      background-color: rgb({{ c['r'] | int }}, {{ c['g'] | int }}, {{ c['b'] | int }}) !important;
    }

```

## Community examples

[@julianlawson's dashboard sensors and chips](https://github.com/morosanmihail/HA-LondonTfL/issues/71#issuecomment-7258622221)

<img width="624" height="56" alt="image" src="https://github.com/user-attachments/assets/d2e5c661-5383-4edb-a2fd-f6c8975ae3fb" />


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