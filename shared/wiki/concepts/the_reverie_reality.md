---
place_id: the_reverie_reality
name: The Reverie (Reality)
aliases: ["Reverie Hotel Lobby"]
parent: penacony_hub
summary: "The physical luxury hotel in Penacony where guests check in and enter the Dreampools."
entry_minutes: 3
known:
  penacony_family: close
  astral_express: knows
map: { x: 1.4384, y: 0.795 }
connections:
  - to: parlor_car
    ways:
      - { by: "Astral Express warp", minutes: 40 }
    note: "Silver Rail warp route to Penacony."
  - to: the_reverie_dreamscape
    ways:
      - { by: "Dreampool", minutes: 2 }
    note: "Entering the Dreamscape through a guestroom Dreampool."
---

# The Reverie (Reality)

Polished marble floors, brass elevators, bellboys, and quiet suites housing silver Dreampools.
