---
place_id: outlying_snow_plains
name: Outlying Snow Plains
aliases: ["Belobog Landing Site", "Snow Plains"]
parent: jarilo_vi_hub
summary: "The windswept snowy expanse outside Belobog’s walls where the Astral Express anchors."
entry_minutes: 6
known:
  jarilo_vi_belobog: knows
  astral_express: knows
map: { x: 0.5572, y: 0.6785 }
connections:
  - to: parlor_car
    ways:
      - { by: "Astral Express warp", minutes: 30 }
    note: "Silver Rail warp route between Herta Space Station and Jarilo-VI."
  - to: belobog_administrative_district
    ways:
      - { by: "walk", minutes: 12 }
    note: "Through the main snow-cleared northern gate into Belobog."
  - to: backwater_pass
    ways:
      - { by: "walk", minutes: 10 }
    note: "A Fragmentum-scarred trail flanking the outer wall."
---

# Outlying Snow Plains

Deep snowdrifts, rusted Automaton wrecks, and the towering heated walls of Belobog rising through the frost.
