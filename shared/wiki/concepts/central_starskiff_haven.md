---
place_id: central_starskiff_haven
name: Central Starskiff Haven
aliases: ["Luofu Market", "Starskiff Plaza"]
parent: xianzhou_luofu_hub
summary: "The lively commercial heart of the Luofu, home to teahouses, street performers, and the Sky-Faring Commission."
entry_minutes: 3
known:
  xianzhou_luofu_faction: close
  astral_express: knows
map: { x: 1.075, y: 0.1248 }
connections:
  - to: exalting_sanctum
    ways:
      - { by: "starskiff", minutes: 5 }
    note: "Express skiff to Exalting Sanctum."
  - to: aurum_alley
    ways:
      - { by: "walk", minutes: 4 }
    note: "Through the lantern-lit archway into Aurum Alley."
  - to: divination_commission_hall
    ways:
      - { by: "starskiff", minutes: 6 }
    note: "Skiff across the sky-canal to the Divination Commission."
  - to: alchemy_commission_hall
    ways:
      - { by: "starskiff", minutes: 7 }
    note: "Skiff to the Alchemy Commission."
---

# Central Starskiff Haven

Sizzling Immortal’s Delight tea stalls, drifting paper lanterns, and the towering Palace of Astrum.
