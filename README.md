# Circle Button

A plugin without code for [Kiosk Satellite](https://github.com/jxlarrea/kiosk-satellite) native dashboards. It brings one card:

- **Circle**, a round button for controls: a disc in a color of your choice whose icon color changes with the entity state and whose icon can swap between an on and an off version. No card material, no Java: only a manifest, a license and files under `assets/`.

The look is inspired by the sub-buttons of [Bubble Card](https://github.com/Clooos/Bubble-Card) for Home Assistant, but this is an independent implementation for Kiosk Satellite's native dashboards, with no code from it and no affiliation.

It needs Kiosk Satellite 2026.12.3 or later.

## The card

One card is one button. Drop several into a grid, a stack or a dashboard section to build a wall of them.

What it does:

- Draws a circle in **Button color** (`#D8ACB6` by default) with the entity's icon centered in it.
- Colors the icon **Icon color when on** while the entity is on and **Icon color when off** while it is off, with a smooth animated transition. An unavailable entity falls back to the skin's inactive color.
- Swaps the icon when **Icon when on** and **Icon when off** are set, for example `mdi:radiator` and `mdi:radiator-off`.
- Takes the icon from the entity unless **Icon** sets one, so a button for a light shows the light's own icon.
- Shows an optional **Label** under the circle.
- Animates color and icon changes.

Tap, hold and double tap come from the card's standard **Actions** editor, the same as on built-in cards: set **Tap** to Toggle, **Hold** to More info, or any script, view or kiosk action. A button without an entity is a static icon button that runs whatever action you give it.

## Settings

| Setting | What it does |
| --- | --- |
| Entity | The entity the button follows and acts on. Leave empty for a static button |
| Icon | A fixed icon. Empty takes the entity's own icon |
| Icon when on | Shown while the entity is on |
| Icon when off | Shown while the entity is off |
| Button color | The disc's color, `#D8ACB6` by default |
| Icon color when on | `#5c2b35` by default |
| Icon color when off | `#ede8d0` by default |
| Button size | The disc's size against the skin's disc size, 150 by default |
| Label | Optional text under the circle |

Whether an entity counts as on follows Kiosk Satellite, the same as the built-in cards: a light, switch or input boolean is on when its state is `on`, a climate is on while it is not off, and so on. The on and off icon swap follows the same signal, so a radiator swaps on its heating state rather than on `hvac_action` alone.

## Installation

Use the button below to open the plugin in your Kiosk Satellite and install it.

[![Install in Kiosk Satellite](https://kiosksatellite.com/img/badges/plugin-add.svg)](https://kiosksatellite.com/redirect/plugin/?repository=ahoy-tf/kiosk-satellite-circle-button)

Or search for `Circle Button` in **Settings > Plugin Manager > Browse plugins** once listed, or choose **Add plugin**, paste this repository's URL and choose **Preview**.
