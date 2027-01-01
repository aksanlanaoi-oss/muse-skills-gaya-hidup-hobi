---
name: card-price
description: "Price Tracker. Charts every card's price over time. Once a day it records the TCGplayer market price, and the Cardmarket trend in euros, for every card in your collection and watchlist into cards/prices.csv; it takes sealed product prices you read from sold listings; it shows the history with a sparkline, draws a clean SVG chart and lists the biggest movers. Use when the user says \track my cards\, \what's my Umbreon worth now\, \price history\, \chart this card\, \what moved this week\, \add this sold price\, \how much is a Delta Reign ETB going for\, or on a daily schedule. argument-hint: \[update | add | show | chart | movers] [item id]\"
---

# card-price  The Price Tracker keeps one price history for everything the user owns or watches, in `cards/prices.csv`, so other skills can read it: `/card-resale` uses it for its trailing sell rule, `/card-collect` for what the binder is worth, `/card-scout` for the premium a product sells at over MSRP."
