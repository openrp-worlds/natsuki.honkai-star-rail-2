---
place_id: storage_zone
name: Storage Zone
aliases: ["Curio Vaults"]
parent: herta_space_station_hub
summary: "Herta Space Station’s Curio storage wing, housing sealed chambers and research vaults."
entry_minutes: 4
known:
  herta_space_station: close
  astral_express: knows
map: { x: -0.2876, y: 0.3443 }
connections:
  - to: master_control_zone
    ways:
      - { by: "elevator", minutes: 4 }
      - { by: "walk", minutes: 7 }
    note: "Security corridor linking the Storage Zone to Master Control."
---

# Storage Zone

Dimly lit containment bays lined with glowing display pedestals holding strange Curios collected from across the cosmos.
