---
place_id: supply_zone
name: Supply Zone
aliases: [Railway Platform, Docking Bay]
parent: herta_space_station_hub
summary: The station's logistics and docking wing, where the Astral Express rests at the Railway Platform.
entry_minutes: 4
known:
  herta_space_station: close
  astral_express: knows
map: { x: -0.0588, y: 0.4305 }
connections:
  - to: master_control_zone
    ways:
      - { by: elevator, minutes: 4 }
      - { by: walk, minutes: 8 }
    note: "Up the central transit lift to the Master Control Zone."
---

# Supply Zone

A vast, high-ceilinged docking bay stacked with IPC supply crates and maintenance scaffolding. The [[astral_express|Astral Express]] sits along the main Railway Platform, watched over by station security guards and curious researchers.
