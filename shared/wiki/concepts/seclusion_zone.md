---
place_id: seclusion_zone
name: Seclusion Zone
aliases: ["Lower Research Wing"]
parent: herta_space_station_hub
summary: "A restricted lower deck of Herta Space Station used for sensitive biological and Swarm experiments."
entry_minutes: 6
known:
  herta_space_station: knows
map: { x: -0.3066, y: 0.6223 }
connections:
  - to: base_zone
    ways:
      - { by: "restricted lift", minutes: 5 }
    note: "Restricted elevator down from the Base Zone."
---

# Seclusion Zone

Quiet, frost-lined laboratories and incubation pods far below the station’s busy upper decks.
