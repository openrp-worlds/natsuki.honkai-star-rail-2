---
place_id: belobog_administrative_district
name: Administrative District
aliases: ["Belobog Square", "Overworld Plaza"]
parent: jarilo_vi_hub
summary: "The bustling heart of Belobog’s Overworld, warmed by Geomarrow vents and lined with stone plazas."
entry_minutes: 4
known:
  jarilo_vi_belobog: close
  astral_express: knows
map: { x: 0.6372, y: 0.6785 }
connections:
  - to: qlipoth_fort
    ways:
      - { by: "walk", minutes: 4 }
    note: "Up the grand stone steps to Qlipoth Fort."
  - to: golden_theater
    ways:
      - { by: "walk", minutes: 3 }
    note: "Across the plaza to the Golden Theater."
  - to: everwinter_museum
    ways:
      - { by: "walk", minutes: 4 }
    note: "Down the eastern avenue to the History and Culture Museum."
  - to: neverwinter_workshop
    ways:
      - { by: "walk", minutes: 4 }
    note: "Past the clocktower to Serval’s workshop."
  - to: boulder_town
    ways:
      - { by: "cable car", minutes: 8 }
    note: "The massive industrial cable car descending into the Underworld."
---

# Administrative District

Cobblestone streets, steaming Geomarrow radiators, newsstands, and the Goethe Hotel overlooking the central fountain.
