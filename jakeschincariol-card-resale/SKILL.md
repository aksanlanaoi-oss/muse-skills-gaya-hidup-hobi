---
name: card-resale
description: "Resale. Scans the upcoming Pokémon TCG drops every week and proposes the ones worth buying, sized to your budget, so /card-snipe can get the pack on release with your yes. Checks everything you hold against its price history with a trailing rule and says hold or sell now: it sells on the way down from the peak, after the high. Works out eBay and TCGplayer fees, drafts the listing and records the sale. Use when the user says \what should I buy this week\, \is it time to sell\, \resell this\, \list my Umbreon\, \what will I net\, \set up the Monday run\, or \it sold\. argument-hint: \[weekly | peak ITEM | fees --price N | list ITEM | sold ITEM]\"
---

# card-resale  Resale is the loop: every Monday it reads the drops card-scout scored, writes the ones worth buying into `cards/orders.json` as proposals, and checks each thing you hold for a sell signal. It drafts the listing when it is time."
