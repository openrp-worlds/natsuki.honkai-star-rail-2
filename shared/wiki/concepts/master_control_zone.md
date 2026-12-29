---
place_id: master_control_zone
name: Master Control Zone
aliases: [Control Deck, Asta's Deck]
parent: herta_space_station_hub
summary: The nerve center of Herta Space Station, housing Asta's command console, the space anchor, and Herta's office.
entry_minutes: 3
known:
  herta_space_station: close
  astral_express: knows
map: { x: -0.2748, y: 0.4839 }
connections:
  - to: base_zone
    ways:
      - { by: elevator, minutes: 4 }
      - { by: walk, minutes: 7 }
    note: "Down the main lift to the Base Zone reception atrium."
---

# Master Control Zone

A sweeping circular deck crowned by a holographic star map and glowing monitor banks. [[asta|Asta]] oversees station operations from the central balustrade, while [[herta|Madam Herta]]'s office sits just off the upper walkway, guarded by one of her motionless puppets.
