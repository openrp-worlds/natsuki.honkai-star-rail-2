---
place_id: party_car
name: Party Car
aliases: ["Express Lounge Bar", "Upper Parlor"]
parent: astral_express_ship
summary: "The bright social dining and bar car aboard the Astral Express, connected off the Parlor Car."
entry_minutes: 1
known:
  astral_express: close
map: { x: 0.34, y: 0.45 }
connections:
  - to: parlor_car
    ways:
      - { by: "walk", minutes: 1 }
    note: "Through the arched doorway from the Parlor Car."
---

# Party Car

Warm brass lamps, plush banquette seating, and a sleek beverage counter where crew and guests unwind between warp jumps.
