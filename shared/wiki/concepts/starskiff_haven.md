---
place_id: starskiff_haven
name: Starskiff Haven
aliases: ["Luofu Docking Port"]
parent: xianzhou_luofu_hub
summary: "The bustling outer port of the Xianzhou Luofu where interstellar vessels and starskiffs dock."
entry_minutes: 4
known:
  xianzhou_luofu_faction: close
  astral_express: knows
map: { x: 1.015, y: 0.1248 }
connections:
  - to: parlor_car
    ways:
      - { by: "Astral Express warp", minutes: 35 }
    note: "Silver Rail warp route to the Xianzhou Luofu."
  - to: central_starskiff_haven
    ways:
      - { by: "starskiff", minutes: 5 }
    note: "Regular Sky-Faring shuttle into Central Starskiff Haven."
  - to: cloudford
    ways:
      - { by: "starskiff", minutes: 6 }
    note: "Cargo skiff route to Cloudford."
---

# Starskiff Haven

Open-air landing piers suspended above swirling clouds, packed with merchant crates and Cloud Knight customs.
