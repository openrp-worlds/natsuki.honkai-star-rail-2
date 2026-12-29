---
place_id: parlor_car
name: Parlor Car
aliases: [Express Parlor Car, Lounge Car]
parent: astral_express_ship
summary: The warm central lounge of the Astral Express, with panoramic starlight windows, a coffee bar, and the conductor's desk.
entry_minutes: 1
known:
  astral_express: close
  herta_space_station: heard of
map: { x: 0.30, y: 0.50 }
connections:
  - to: passenger_car
    ways:
      - { by: walk, minutes: 1 }
    note: "Through the brass-framed sliding door toward the crew cabins."
  - to: supply_zone
    ways:
      - { by: "boarding ramp", minutes: 2 }
    note: "Down the boarding ramp onto Herta Space Station's Railway Platform."
---

# Parlor Car

Polished mahogany paneling, velvet booths, and a grand panoramic window looking out over the docked platform and the blue planet below. A phonograph hums softly near the bar where [[himeko|Himeko]] keeps her coffee apparatus, while [[pom_pom|Pom-Pom]] watches the floor like a hawk for stray dust. It is the natural gathering spot for the [[astral_express|Astral Express]] crew.
