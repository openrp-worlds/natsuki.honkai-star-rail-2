---
place_id: boulder_town
name: Boulder Town
aliases: ["Underworld Hub"]
parent: jarilo_vi_hub
summary: "The largest settlement in Belobog’s subterranean Underworld, lit by lanterns and Geomarrow furnaces."
entry_minutes: 8
known:
  jarilo_vi_belobog: close
  astral_express: knows
map: { x: 0.6372, y: 0.7785 }
connections:
  - to: natasha_clinic
    ways:
      - { by: "walk", minutes: 2 }
    note: "Down the side street to the Underworld’s only clinic."
  - to: fight_club
    ways:
      - { by: "walk", minutes: 2 }
    note: "Around the corner to the Boulder Town Fight Club."
  - to: great_mine
    ways:
      - { by: "walk", minutes: 6 }
    note: "Through the southern tunnel toward the Geomarrow mines."
  - to: rivet_town
    ways:
      - { by: "walk", minutes: 7 }
    note: "Along the old service road into Rivet Town."
  - to: robot_settlement
    ways:
      - { by: "walk", minutes: 8 }
    note: "North through the scrapyard to the Robot Settlement."
---

# Boulder Town

Crowded stone alleys, sizzling street-food stalls, miners resting after shifts, and Wildfire lookouts.
