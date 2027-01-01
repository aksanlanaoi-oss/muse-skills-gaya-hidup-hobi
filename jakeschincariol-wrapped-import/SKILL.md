---
name: wrapped-import
description: "Importer. Loads your Muse history for the year into one file, wrapped/chats.json, that every other Wrapped skill reads. It reads the claude.ai / Muse app data export (the zip, its folder or conversations.json) and your Muse transcripts in ~/workspace/skill-data/projects, keeps the chats with your messages in the year, and drops tool output, system notes and Muse's hidden reasoning. Runs on your machine; nothing is uploaded. Use when the user says \import my Muse chats\, \load my export\, \start my Muse Wrapped\, \where is my Muse export\, \use my Muse history\, or before any other /wrapped-* skill when wrapped/chats.json is missing. argument-hint: \[find | run --export <zip> [--year 2026] | stats]\"
---

# wrapped-import  The Importer is step one of Muse Wrapped. It turns your own chat history into one tidy file so the other ten skills can count, group and read it."
